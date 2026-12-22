<!--
  论坛列表页（D 负责）
  分区：薄荷色 Hero ｜ 板块 Tabs + 排序 + 计数 ｜ 单列帖子流（最大 920px 居中）+ 分页
  状态同步：board / sort / page 双向同步至 URL query，刷新与浏览器前进后退完全还原。
-->
<script setup>
import { computed, onBeforeUnmount, onMounted, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import * as db from '../../data/db.js'
import { BOARDS, isBoard } from '../../types/db.js'
import { usePagination } from '../../composables/usePagination.js'
import { useToast } from '../../composables/useToast.js'
import BaseButton from '../../components/ui/BaseButton.vue'
import BaseSelect from '../../components/ui/BaseSelect.vue'
import EmptyState from '../../components/ui/EmptyState.vue'
import SkeletonBlock from '../../components/ui/SkeletonBlock.vue'
import BoardTabs from '../../components/forum/BoardTabs.vue'
import PostCard from '../../components/forum/PostCard.vue'

const PAGE_SIZE = 6
const DEFAULT_SORT = 'reply'
const SORT_OPTIONS = [
  { value: 'reply', label: '最新回复' },
  { value: 'hot', label: '最热讨论（赞×2+评×3）' },
  { value: 'latest', label: '最新发布' },
]
const VALID_SORTS = SORT_OPTIONS.map((item) => item.value)

/**
 * 热度公式（写死在注释里，答辩能讲）：
 * 热度 = 点赞数 × 2 + 评论数 × 3，同分按发帖时间倒序
 */
function calcPostHeat(likeCount, commentCount) {
  return likeCount * 2 + commentCount * 3
}

const route = useRoute()
const router = useRouter()
const toast = useToast()

const loading = ref(true)
let skeletonTimer = null

// 静态番剧目录：只取一次，避免切换板块或翻页时重复查库
const animeMap = Object.fromEntries(db.listAnime().map((anime) => [anime.id, anime]))

const currentUid = computed(() => {
  void db.dbTick.value
  return db.currentUserId()
})

const userMap = computed(() => {
  void db.dbTick.value
  return Object.fromEntries(db.listUsers().map((user) => [user.id, user]))
})

/**
 * 全量帖子聚合计算：仅在 dbTick 变化（发帖/评论/点赞/重置）时重算一次；
 * 板块切换、排序切换、翻页均直接在内存派生，不重复查库（满足无重复取数要求）。
 */
const enrichedPosts = computed(() => {
  void db.dbTick.value
  const uid = currentUid.value
  return db.listPosts().map((post) => {
    const comments = db.listComments(post.id)
    const commentCount = comments.length
    const lastReplyAt = commentCount > 0 ? comments[commentCount - 1].createdAt : 0
    const lastActiveAt = Math.max(post.createdAt, lastReplyAt)
    const likeCount = Array.isArray(post.likedBy) ? post.likedBy.length : 0
    const heat = calcPostHeat(likeCount, commentCount)
    const liked = Boolean(uid && Array.isArray(post.likedBy) && post.likedBy.includes(uid))

    return {
      post,
      author: userMap.value[post.authorId] || null,
      anime: post.animeId ? animeMap[post.animeId] || null : null,
      commentCount,
      lastReplyAt,
      lastActiveAt,
      likeCount,
      heat,
      liked,
    }
  })
})

const totalCommentsCount = computed(() =>
  enrichedPosts.value.reduce((sum, item) => sum + item.commentCount, 0),
)

/* ---------------- URL Query 状态单一真相 ---------------- */
const activeBoard = computed(() => {
  const raw = String(route.query.board || '')
  return isBoard(raw) ? raw : ''
})

const activeSort = computed(() => {
  const raw = String(route.query.sort || '')
  return VALID_SORTS.includes(raw) ? raw : DEFAULT_SORT
})

const boardTabItems = computed(() => {
  const counts = Object.fromEntries(BOARDS.map((board) => [board, 0]))
  enrichedPosts.value.forEach((row) => {
    if (row.post.board in counts) counts[row.post.board] += 1
  })
  return [
    { value: '', label: '全部', count: enrichedPosts.value.length },
    ...BOARDS.map((board) => ({
      value: board,
      label: board,
      count: counts[board] || 0,
    })),
  ]
})

const filteredAndSorted = computed(() => {
  const board = activeBoard.value
  const sort = activeSort.value

  const subset = board
    ? enrichedPosts.value.filter((row) => row.post.board === board)
    : enrichedPosts.value

  return subset.slice().sort((a, b) => {
    if (sort === 'hot') {
      // 热度 = 点赞×2 + 评论×3；同分按发帖时间倒序，再按 id 兜底保证稳定
      return (
        b.heat - a.heat || b.post.createdAt - a.post.createdAt || (a.post.id < b.post.id ? 1 : -1)
      )
    }
    if (sort === 'latest') {
      return b.post.createdAt - a.post.createdAt || (a.post.id < b.post.id ? 1 : -1)
    }
    // 默认 reply：按最后活跃时间（最后回复或发帖时间）倒序，同分按发帖时间倒序
    return (
      b.lastActiveAt - a.lastActiveAt ||
      b.post.createdAt - a.post.createdAt ||
      (a.post.id < b.post.id ? 1 : -1)
    )
  })
})

/* ---------------- 分页与 URL 页码双向同步 ---------------- */
const { page, total, totalPages, paged, pages, rangeText, go } = usePagination(
  () => filteredAndSorted.value,
  { pageSize: PAGE_SIZE },
)

function buildQuery(next) {
  const query = {}
  if (next.board && isBoard(next.board)) query.board = next.board
  if (next.sort && next.sort !== DEFAULT_SORT) query.sort = next.sort
  if (next.page && next.page > 1) query.page = String(next.page)
  return query
}

function isSameQuery(a, b) {
  const aKeys = Object.keys(a)
  const bKeys = Object.keys(b)
  return aKeys.length === bKeys.length && aKeys.every((key) => String(a[key]) === String(b[key]))
}

function updateQuery(patch, options = {}) {
  const next = {
    board: activeBoard.value,
    sort: activeSort.value,
    page: 1,
    ...patch,
  }
  const query = buildQuery(next)
  if (isSameQuery(query, route.query)) return
  const method = options.replace ? 'replace' : 'push'
  router[method]({ name: 'forum', query })
}

const pageParam = computed(() => {
  const num = Number(route.query.page)
  return Number.isFinite(num) && num >= 1 ? Math.floor(num) : 1
})

watch(
  [pageParam, totalPages],
  () => {
    const max = totalPages.value
    const clamped = pageParam.value > max ? 1 : pageParam.value
    if (page.value !== clamped) page.value = clamped
    if (clamped !== pageParam.value) updateQuery({ page: clamped }, { replace: true })
  },
  { immediate: true },
)

watch(page, (val) => {
  if (val !== pageParam.value) updateQuery({ page: val })
})

/* ---------------- 交互动作 ---------------- */
function onChangeBoard(board) {
  updateQuery({ board, page: 1 })
}

function onChangeSort(sort) {
  updateQuery({ sort, page: 1 })
}

function goPage(target) {
  go(target)
  window.scrollTo({ top: 0, behavior: 'smooth' })
}

function goCreate(board = activeBoard.value) {
  const query = board && isBoard(board) ? { board } : {}
  router.push({ name: 'forum-new', query })
}

function openPost(postId) {
  router.push({ name: 'forum-detail', params: { id: postId } })
}

function handleToggleLike(postId) {
  const result = db.toggleLike(postId)
  if (!result) {
    toast.error('请先登录后再点赞')
    return
  }
  toast.info(result.liked ? '已赞同这篇帖子 ♥' : '已取消点赞')
}

onMounted(() => {
  skeletonTimer = setTimeout(() => {
    loading.value = false
  }, 200)
})

onBeforeUnmount(() => {
  if (skeletonTimer) clearTimeout(skeletonTimer)
})
</script>

<template>
  <div class="container page forum">
    <!-- 薄荷色 Hero 区 -->
    <header class="hero-band hero-band--mint forum__hero">
      <div class="forum__hero-main">
        <p class="forum__crumb">番迹 ANIMETRACE / 社区论坛</p>
        <h1 class="title-card forum__title">大家在聊什么</h1>
        <p class="forum__lead">
          看完番有话想说、书荒想求安利、或者只想找人聊聊那句戳中你的台词——发在这里，都会被同好看得见。
        </p>
      </div>

      <div class="forum__hero-side">
        <div class="forum__counters" aria-label="论坛概览">
          <div class="forum__counter-card">
            <strong class="num">{{ enrichedPosts.length }}</strong>
            <span>全部主题</span>
          </div>
          <div class="forum__counter-card">
            <strong class="num">{{ totalCommentsCount }}</strong>
            <span>讨论回复</span>
          </div>
        </div>
        <BaseButton variant="coral" size="lg" @click="goCreate()">＋ 发一个新帖</BaseButton>
      </div>
    </header>

    <!-- 居中单列主体（最大 920px） -->
    <div class="forum__feed">
      <!-- 板块切换 + 排序工具栏 -->
      <section class="forum__toolbar paper" aria-label="板块与排序">
        <BoardTabs
          :model-value="activeBoard"
          :boards="boardTabItems"
          @update:model-value="onChangeBoard"
        />

        <div class="forum__toolbar-right">
          <span class="forum__hit-count">
            {{ activeBoard ? `「${activeBoard}」` : '全部板块' }} · 共
            <strong class="mono">{{ total }}</strong> 帖
          </span>
          <div class="forum__sort">
            <label class="sr-only" for="forum-sort">帖子排序方式</label>
            <BaseSelect
              id="forum-sort"
              :model-value="activeSort"
              :options="SORT_OPTIONS"
              @update:model-value="onChangeSort"
            />
          </div>
        </div>
      </section>

      <!-- 首屏加载骨架屏（切换板块不重触发） -->
      <div v-if="loading" class="forum__skeleton" aria-label="帖子加载中">
        <div v-for="idx in 4" :key="idx" class="forum__skeleton-card paper">
          <div class="row">
            <SkeletonBlock width="38px" height="38px" circle />
            <div class="grow">
              <SkeletonBlock width="140px" height="14px" />
            </div>
          </div>
          <SkeletonBlock width="68%" height="22px" />
          <SkeletonBlock :lines="2" height="14px" />
        </div>
      </div>

      <!-- 全站空状态 -->
      <EmptyState
        v-else-if="enrichedPosts.length === 0"
        icon="✉"
        title="论坛还没有第一篇帖子"
        description="成为第一个在这里开启讨论的人吧。"
        action-label="＋ 发一个新帖"
        @action="goCreate('')"
      />

      <!-- 当前板块空状态（如初始的「资源/情报」板块） -->
      <EmptyState
        v-else-if="filteredAndSorted.length === 0"
        icon="✎"
        :title="`「${activeBoard}」板块还没人发帖`"
        description="可以去当这个板块的第一位楼主，或者切回全部板块看看大家正在聊什么。"
      >
        <template #action>
          <div class="forum__empty-actions">
            <BaseButton variant="coral" size="sm" @click="goCreate(activeBoard)">
              ＋ 在「{{ activeBoard }}」发第一帖
            </BaseButton>
            <BaseButton variant="soft" size="sm" @click="onChangeBoard('')">
              查看全部板块
            </BaseButton>
          </div>
        </template>
      </EmptyState>

      <!-- 帖子单列列表 -->
      <section v-else class="forum__list" aria-live="polite">
        <PostCard
          v-for="row in paged"
          :key="row.post.id"
          :post="row.post"
          :author="row.author"
          :anime="row.anime"
          :comment-count="row.commentCount"
          :heat="row.heat"
          :last-reply-at="row.lastReplyAt"
          :liked="row.liked"
          @open="openPost"
          @like="handleToggleLike"
          @select-board="onChangeBoard"
        />
      </section>

      <!-- 分页条：总条数超过单页上限时显示 -->
      <nav v-if="!loading && total > PAGE_SIZE" class="pager" aria-label="帖子列表分页">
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

        <BaseButton
          size="sm"
          variant="soft"
          :disabled="page >= totalPages"
          @click="goPage(page + 1)"
        >
          下一页 →
        </BaseButton>

        <p class="pager__range">{{ rangeText }}</p>
      </nav>
    </div>
  </div>
</template>

<style scoped>
.forum {
  display: flex;
  flex-direction: column;
  gap: var(--sp-5);
}

.forum__hero {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-5);
}

.forum__hero-main {
  flex: 1;
  min-width: 260px;
}

.forum__crumb {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--ink-2);
  margin-bottom: var(--sp-3);
}

.forum__title {
  font-family: var(--font-display);
}

.forum__lead {
  margin-top: var(--sp-3);
  max-width: 52ch;
  padding: var(--sp-2) var(--sp-3);
  border: var(--border);
  background: var(--paper-3);
  font-size: var(--fs-sm);
  line-height: 1.7;
}

.forum__hero-side {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: var(--sp-3);
}

.forum__counters {
  display: flex;
  gap: var(--sp-2);
}

.forum__counter-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  min-width: 84px;
  padding: var(--sp-2) var(--sp-3);
  border: var(--border);
  border-radius: var(--r-sm);
  background: var(--paper-3);
  box-shadow: var(--shadow-hard-sm);
}

.forum__counter-card strong {
  font-size: var(--fs-xl);
  line-height: 1.1;
}

.forum__counter-card span {
  font-size: var(--fs-xs);
  color: var(--ink-3);
  font-weight: 700;
}

/* 项目说明 5.4：帖子列表单列，最大 920px 居中 */
.forum__feed {
  width: 100%;
  max-width: 920px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: var(--sp-4);
}

.forum__toolbar {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  padding: var(--sp-4);
}

.forum__toolbar-right {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-3);
  padding-top: var(--sp-3);
  border-top: var(--border-soft);
}

.forum__hit-count {
  font-size: var(--fs-sm);
  color: var(--ink-2);
}

.forum__sort {
  width: 220px;
}

.forum__skeleton,
.forum__list {
  display: flex;
  flex-direction: column;
  gap: var(--sp-4);
}

.forum__skeleton-card {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  padding: var(--sp-5);
}

.forum__empty-actions {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: var(--sp-2);
}

.pager {
  display: flex;
  align-items: center;
  justify-content: center;
  flex-wrap: wrap;
  gap: var(--sp-2);
  margin-top: var(--sp-2);
  padding: var(--sp-3) var(--sp-4);
  border: var(--border);
  border-radius: var(--r-md);
  background: var(--paper-3);
  box-shadow: var(--shadow-hard-sm);
}

.pager__pages {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  align-items: center;
  gap: 6px;
}

.pager__num {
  min-width: 36px;
  height: 36px;
  padding: 0 8px;
  border: var(--border);
  border-radius: var(--r-xs);
  background: var(--paper-3);
  font-family: var(--font-mono);
  font-size: var(--fs-sm);
  font-weight: 700;
}

.pager__num:hover {
  background: var(--paper-2);
}

.pager__num.is-active {
  background: var(--sun);
  box-shadow: var(--shadow-hard-sm);
}

.pager__gap {
  padding: 0 4px;
  color: var(--ink-3);
}

.pager__range {
  margin-left: var(--sp-2);
  font-size: var(--fs-xs);
  color: var(--ink-3);
  font-variant-numeric: tabular-nums;
}

@media (max-width: 767px) {
  .forum__hero-side {
    width: 100%;
    align-items: stretch;
  }

  .forum__counters {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .forum__hero-side :deep(.btn) {
    width: 100%;
  }

  .forum__toolbar {
    padding: var(--sp-3);
  }

  .forum__toolbar-right {
    flex-direction: column;
    align-items: stretch;
  }

  .forum__sort {
    width: 100%;
  }

  .pager__range {
    width: 100%;
    margin-left: 0;
    text-align: center;
  }
}
</style>
