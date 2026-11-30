<script setup>
/**
 * 番剧库（B 负责）
 * 搜索 / 标签·年份·状态组合筛选 / 三种排序 / 8 条一页 / 海报墙·列表双视图 / 详情弹窗 / 收藏
 * 筛选项全部写进 URL query（q / tags / status / year / sort / page / view），刷新和分享都能复现。
 * 数据只走 db.js 与 useStats()，不碰 localStorage、不 import seed。
 */
import { computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import * as db from '../../data/db.js'
import { usePagination } from '../../composables/usePagination.js'
import { useToast } from '../../composables/useToast.js'
import LibraryStats from './components/LibraryStats.vue'
import FilterBar from './components/FilterBar.vue'
import AnimeCard from './components/AnimeCard.vue'
import AnimeDetailModal from './components/AnimeDetailModal.vue'
import EmptyState from '../../components/ui/EmptyState.vue'
import BaseButton from '../../components/ui/BaseButton.vue'

const PAGE_SIZE = 8
const DEFAULT_SORT = 'score-desc'
const SORTS = ['score-desc', 'score-asc', 'year-desc', 'year-asc', 'pop-desc', 'pop-asc']

const route = useRoute()
const router = useRouter()
const toast = useToast()
const uid = db.currentUserId()

const catalog = db.listAnime()

/* ---------------- 手帐条目：收藏 / 状态 / 我的评分都在这张表 ---------------- */
const entryMap = computed(() => {
  void db.dbTick.value
  const map = {}
  db.listJournal(uid).forEach((entry) => {
    map[entry.animeId] = entry
  })
  return map
})

/* ---------------- 筛选条件：唯一真相是 URL ---------------- */
const filters = computed(() => {
  const query = route.query
  return {
    q: String(query.q || ''),
    tags: query.tags ? String(query.tags).split(',').filter(Boolean) : [],
    status: String(query.status || ''),
    year: String(query.year || ''),
    sort: SORTS.includes(String(query.sort)) ? String(query.sort) : DEFAULT_SORT,
    view: query.view === 'list' ? 'list' : 'grid',
  }
})

const yearHit = {
  gte2020: (anime) => anime.year >= 2020,
  '2015-2019': (anime) => anime.year >= 2015 && anime.year <= 2019,
  '2010-2014': (anime) => anime.year >= 2010 && anime.year <= 2014,
  lte2009: (anime) => anime.year <= 2009,
}

const filtered = computed(() => {
  const { q, tags, status, year, sort } = filters.value
  const words = q
    .trim()
    .toLowerCase()
    .split(/\s+/)
    .filter(Boolean)

  const list = catalog.filter((anime) => {
    if (words.length) {
      const haystack = `${anime.title} ${anime.titleJp} ${anime.studio} ${anime.tags.join(' ')}`.toLowerCase()
      if (!words.every((word) => haystack.includes(word))) return false
    }
    if (tags.length && !tags.some((tag) => anime.tags.includes(tag))) return false
    if (status) {
      const entry = entryMap.value[anime.id]
      if (!entry || entry.status !== status) return false
    }
    if (year) {
      const match = yearHit[year]
      if (match && !match(anime)) return false
    }
    return true
  })

  const [field, direction] = sort.split('-')
  const key = field === 'score' ? 'externalScore' : field === 'year' ? 'year' : 'popularity'
  const sign = direction === 'asc' ? 1 : -1
  return list.slice().sort((a, b) => {
    const diff = (a[key] - b[key]) * sign
    // 同分兜底：年份新→旧、热度高→低、id 升序，保证切换排序时顺序不跳
    return diff || b.year - a.year || b.popularity - a.popularity || (a.id < b.id ? -1 : 1)
  })
})

/* ---------------- 分页：页码也进 URL ---------------- */
const { page, total, totalPages, paged, pages, rangeText, go } = usePagination(
  () => filtered.value,
  { pageSize: PAGE_SIZE },
)

function buildQuery(next) {
  const query = {}
  if (next.q) query.q = next.q
  if (next.tags && next.tags.length) query.tags = next.tags.join(',')
  if (next.status) query.status = next.status
  if (next.year) query.year = next.year
  if (next.sort && next.sort !== DEFAULT_SORT) query.sort = next.sort
  if (next.view === 'list') query.view = 'list'
  if (next.page && next.page > 1) query.page = String(next.page)
  return query
}

function sameQuery(a, b) {
  const keys = Object.keys(a)
  return keys.length === Object.keys(b).length && keys.every((key) => a[key] === b[key])
}

function apply(patch, options = {}) {
  const next = {
    q: filters.value.q,
    tags: filters.value.tags,
    status: filters.value.status,
    year: filters.value.year,
    sort: filters.value.sort,
    view: filters.value.view,
    page: 1,
    ...patch,
  }
  const query = buildQuery(next)
  if (sameQuery(query, route.query)) return
  const method = options.replace ? 'replace' : 'push'
  router[method]({ path: '/library', query })
}

/* ---------------- 筛选交互 ---------------- */
function onSearch(value) {
  apply({ q: value.trim() }, { replace: true })
}

function onToggleTag(tag) {
  const tags = filters.value.tags.includes(tag)
    ? filters.value.tags.filter((item) => item !== tag)
    : [...filters.value.tags, tag]
  apply({ tags })
}

function onUpdate({ key, value }) {
  apply({ [key]: value })
}

function onClear({ key, value }) {
  if (key === 'tags') {
    apply({ tags: filters.value.tags.filter((item) => item !== value) })
    return
  }
  apply({ [key]: '' })
}

function onReset() {
  router.push({ path: '/library' })
}

function onToggleView(view) {
  apply({ view })
}

/* ---------------- 页码 ↔ URL ---------------- */
const pageParam = computed(() => {
  const value = Number(route.query.page)
  return Number.isFinite(value) && value >= 1 ? Math.floor(value) : 1
})

watch(
  [pageParam, totalPages],
  () => {
    const last = totalPages.value
    // 越界一律回第 1 页（验收项 F10），不留在空页
    const target = pageParam.value > last ? 1 : pageParam.value
    if (page.value !== target) page.value = target
    if (target !== pageParam.value) apply({ page: target }, { replace: true })
  },
  { immediate: true },
)

watch(page, (value) => {
  if (value !== pageParam.value) apply({ page: value })
})

function goPage(target) {
  go(target)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

/* ---------------- 详情弹窗与收藏 ---------------- */
const activeAnime = ref(null)
const modalOpen = ref(false)

function openDetail(anime) {
  activeAnime.value = anime
  modalOpen.value = true
}

function toggleFavorite(anime) {
  const result = db.toggleFavorite(anime.id, uid)
  if (!result) {
    toast.error('请先登录再收藏')
    return
  }
  toast.success(result.favorite ? `已收藏《${anime.title}》` : `已取消收藏《${anime.title}》`)
}

const activeEntry = computed(() =>
  activeAnime.value ? entryMap.value[activeAnime.value.id] || null : null,
)
</script>

<template>
  <div class="container page library">
    <header class="hero-band hero-band--coral library__hero">
      <p class="library__crumb">番迹 ANIMETRACE / 番剧库</p>
      <h1 class="title-card library__title">我的番剧库</h1>
      <p class="library__lead">
        {{ catalog.length }} 部番的目录，搜、筛、翻页、收藏都在这一步。点卡片看详情，不用离开这页。
      </p>
    </header>

    <LibraryStats class="library__stats" />

    <FilterBar
      :filters="filters"
      :result-count="total"
      :total-count="catalog.length"
      @search="onSearch"
      @toggle-tag="onToggleTag"
      @update="onUpdate"
      @clear="onClear"
      @reset="onReset"
      @toggle-view="onToggleView"
    />

    <section class="library__list" aria-live="polite">
      <div v-if="!filtered.length" class="library__empty">
        <EmptyState
          icon="⌕"
          title="这组条件没筛出番"
          description="换个关键词，或者把标签、状态、年份都放开试试。"
          action-label="清空全部筛选"
          @action="onReset"
        />
      </div>

      <div v-else class="wall" :class="{ 'is-list': filters.view === 'list' }">
        <AnimeCard
          v-for="anime in paged"
          :key="anime.id"
          :anime="anime"
          :entry="entryMap[anime.id] || null"
          :keyword="filters.q"
          @open="openDetail"
          @favorite="toggleFavorite"
        />
      </div>
    </section>

    <nav v-if="total > PAGE_SIZE" class="pager" aria-label="分页">
      <BaseButton size="sm" variant="soft" :disabled="page <= 1" @click="goPage(page - 1)">
        ← 上一页
      </BaseButton>

      <ul class="pager__pages">
        <li v-for="(item, index) in pages" :key="`${item}-${index}`">
          <span v-if="item === '...'" class="pager__gap">…</span>
          <button
            v-else
            type="button"
            class="pager__num"
            :class="{ 'is-active': item === page }"
            :aria-current="item === page ? 'page' : undefined"
            @click="goPage(item)"
          >
            {{ item }}
          </button>
        </li>
      </ul>

      <BaseButton size="sm" variant="soft" :disabled="page >= totalPages" @click="goPage(page + 1)">
        下一页 →
      </BaseButton>

      <p class="pager__range">{{ rangeText }}</p>
    </nav>

    <AnimeDetailModal
      v-model="modalOpen"
      :anime="activeAnime"
      :entry="activeEntry"
      @favorite="toggleFavorite"
    />
  </div>
</template>

<style scoped>
.library {
  display: flex;
  flex-direction: column;
  gap: var(--sp-5);
}

.library__crumb {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--ink-2);
  margin-bottom: var(--sp-3);
}

.library__title {
  font-family: var(--font-display);
}

.library__lead {
  margin-top: var(--sp-3);
  max-width: 48ch;
  padding: var(--sp-2) var(--sp-3);
  border: var(--border);
  background: var(--paper-3);
  font-size: var(--fs-sm);
  line-height: 1.7;
}

.library__list {
  min-height: 220px;
}

.wall {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 26px 18px;
}

/* 列表视图：同一个 DOM 只换排列方式，不重新取数 */
.wall.is-list {
  grid-template-columns: 1fr;
  gap: var(--sp-3);
}

.wall.is-list :deep(.card) {
  grid-template-rows: none;
  grid-template-columns: 104px minmax(0, 1fr);
}

.wall.is-list :deep(.card__cover) {
  height: 100%;
  border-right: var(--bw) solid var(--ink);
  border-bottom: none;
}

.wall.is-list :deep(.card__img) {
  height: 100%;
  aspect-ratio: auto;
  object-fit: cover;
}

.wall.is-list :deep(.card__body) {
  justify-content: center;
  padding: var(--sp-3) var(--sp-4);
}

.wall.is-list :deep(.card__title) {
  font-size: var(--fs-lg);
}

.wall.is-list :deep(.card__head) {
  justify-content: flex-start;
  gap: var(--sp-2);
}

.wall.is-list :deep(.card__brief) {
  display: block;
  max-height: 3.6em;
  overflow: hidden;
  margin-top: var(--sp-1);
  font-size: var(--fs-xs);
  line-height: 1.8;
  color: var(--ink-3);
}

.wall.is-list :deep(.card__mine) {
  margin-top: var(--sp-1);
  padding-top: 2px;
  border-top: none;
}

.library__empty {
  padding: var(--sp-4) 0;
}

.pager {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--sp-3);
  flex-wrap: wrap;
  padding-top: var(--sp-2);
}

.pager__pages {
  display: flex;
  align-items: center;
  gap: 6px;
  margin: 0;
  padding: 0;
  list-style: none;
}

.pager__num,
.pager__gap {
  display: grid;
  place-items: center;
  min-width: 34px;
  height: 34px;
  padding: 0 8px;
  border: var(--bw) solid var(--ink);
  border-radius: var(--r-sm);
  background: var(--paper-3);
  box-shadow: var(--shadow-hard-sm);
  font-family: var(--font-mono);
  font-size: var(--fs-sm);
  font-weight: 700;
  color: var(--ink);
  cursor: pointer;
  transition:
    transform var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease);
}

.pager__num:hover {
  transform: translate(-1px, -1px);
  box-shadow: 3px 3px 0 var(--ink);
}

.pager__num.is-active {
  background: var(--ink);
  color: var(--paper);
  transform: translate(1px, 1px);
  box-shadow: none;
}

.pager__gap {
  border-color: transparent;
  box-shadow: none;
  background: transparent;
  cursor: default;
}

.pager__range {
  width: 100%;
  text-align: center;
  font-family: var(--font-mono);
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

@media (max-width: 1023px) {
  .wall {
    grid-template-columns: repeat(3, minmax(0, 1fr));
  }
}

@media (max-width: 767px) {
  .wall {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 18px 12px;
  }

  .library {
    gap: var(--sp-4);
  }

  .wall.is-list :deep(.card) {
    grid-template-columns: 88px minmax(0, 1fr);
  }

  .wall.is-list :deep(.card__body) {
    padding: var(--sp-2) var(--sp-3);
  }

  .wall.is-list :deep(.card__title) {
    font-size: var(--fs-md);
  }

  .wall.is-list :deep(.card__mine) {
    display: none;
  }
}

@media (max-width: 360px) {
  .wall {
    grid-template-columns: 1fr;
  }
}
</style>
