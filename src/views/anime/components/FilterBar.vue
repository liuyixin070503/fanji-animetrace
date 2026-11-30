<script setup>
/**
 * 筛选台（B 负责）：搜索 + 标签 + 状态 + 年份 + 排序 + 双视图切换
 * 只负责把「用户想筛什么」抛出去，真正的过滤和 URL 同步在页面里做。
 */
import { computed, onBeforeUnmount, ref, watch } from 'vue'
import BaseInput from '../../../components/ui/BaseInput.vue'
import BaseSelect from '../../../components/ui/BaseSelect.vue'
import BaseTag from '../../../components/ui/BaseTag.vue'
import BaseButton from '../../../components/ui/BaseButton.vue'
import { debounce } from '../../../utils/format.js'
import { STATUS_LIST, TAG_POOL } from '../../../types/db.js'

const props = defineProps({
  filters: { type: Object, required: true },
  resultCount: { type: Number, default: 0 },
  totalCount: { type: Number, default: 0 },
})

const emit = defineEmits(['search', 'toggle-tag', 'update', 'reset', 'toggle-view'])

const keyword = ref(props.filters.q)
watch(
  () => props.filters.q,
  (next) => {
    if (next !== keyword.value) keyword.value = next
  },
)

const pushSearch = debounce((value) => emit('search', value), 300)
function onInput(value) {
  keyword.value = value
  pushSearch(value)
}

const statusOptions = [
  { value: '', label: '全部状态' },
  ...STATUS_LIST.map((status) => ({ value: status, label: status })),
]

const yearOptions = [
  { value: '', label: '全部年份' },
  { value: 'gte2020', label: '2020 及以后' },
  { value: '2015-2019', label: '2015 — 2019' },
  { value: '2010-2014', label: '2010 — 2014' },
  { value: 'lte2009', label: '2009 及以前' },
]

const sortOptions = [
  { value: 'score-desc', label: '评分 高 → 低' },
  { value: 'score-asc', label: '评分 低 → 高' },
  { value: 'year-desc', label: '年份 新 → 旧' },
  { value: 'year-asc', label: '年份 旧 → 新' },
  { value: 'pop-desc', label: '热度 高 → 低' },
  { value: 'pop-asc', label: '热度 低 → 高' },
]

const activeChips = computed(() => {
  const chips = []
  props.filters.tags.forEach((tag) => chips.push({ key: 'tags', value: tag, label: `标签：${tag}` }))
  if (props.filters.status) chips.push({ key: 'status', value: props.filters.status, label: `状态：${props.filters.status}` })
  if (props.filters.year) {
    const hit = yearOptions.find((item) => item.value === props.filters.year)
    chips.push({ key: 'year', value: props.filters.year, label: `年份：${hit ? hit.label : props.filters.year}` })
  }
  if (props.filters.q) chips.push({ key: 'q', value: '', label: `关键词：${props.filters.q}` })
  return chips
})

const hasFilter = computed(() => activeChips.value.length > 0)

onBeforeUnmount(() => pushSearch.cancel())
</script>

<template>
  <section class="filter paper" aria-label="番剧筛选">
    <header class="filter__head">
      <div>
        <h2 class="filter__title">筛选台 <span class="filter__en">FILTER LAB</span></h2>
        <p class="filter__sub">
          共 <strong class="num">{{ totalCount }}</strong> 部 · 命中
          <strong class="num">{{ resultCount }}</strong> 部
        </p>
      </div>

      <div class="filter__tools">
        <div class="filter__views" role="group" aria-label="切换浏览方式">
          <BaseButton
            size="sm"
            :variant="filters.view === 'grid' ? 'dark' : 'soft'"
            @click="emit('toggle-view', 'grid')"
          >
            海报墙
          </BaseButton>
          <BaseButton
            size="sm"
            :variant="filters.view === 'list' ? 'dark' : 'soft'"
            @click="emit('toggle-view', 'list')"
          >
            列表
          </BaseButton>
        </div>
        <BaseButton size="sm" variant="ghost" :disabled="!hasFilter" @click="emit('reset')">
          恢复默认
        </BaseButton>
      </div>
    </header>

    <div class="filter__fields">
      <BaseInput
        :model-value="keyword"
        class="filter__search"
        type="search"
        placeholder="搜番名 / 日文名 / 制作公司…"
        aria-label="搜索番剧"
        @update:model-value="onInput"
      />
      <BaseSelect
        :model-value="filters.status"
        :options="statusOptions"
        label="观看状态"
        size="sm"
        @change="(value) => emit('update', { key: 'status', value })"
      />
      <BaseSelect
        :model-value="filters.year"
        :options="yearOptions"
        label="年份"
        size="sm"
        @change="(value) => emit('update', { key: 'year', value })"
      />
      <BaseSelect
        :model-value="filters.sort"
        :options="sortOptions"
        label="排序"
        size="sm"
        @change="(value) => emit('update', { key: 'sort', value })"
      />
    </div>

    <div class="filter__tags">
      <span class="filter__tags-label">标签</span>
      <div class="filter__tags-list">
        <BaseTag
          v-for="tag in TAG_POOL"
          :key="tag"
          :label="tag"
          :tone="filters.tags.includes(tag) ? 'sun' : 'paper'"
          :active="filters.tags.includes(tag)"
          clickable
          size="sm"
          @click="emit('toggle-tag', tag)"
        />
      </div>
    </div>

    <div v-if="hasFilter" class="filter__active">
      <span class="filter__tags-label">已选</span>
      <BaseTag
        v-for="chip in activeChips"
        :key="`${chip.key}-${chip.value}`"
        :label="chip.label"
        tone="mint"
        size="sm"
        removable
        @remove="emit('clear', { key: chip.key, value: chip.value })"
      />
    </div>
  </section>
</template>

<style scoped>
.filter {
  padding: var(--sp-4);
}

.filter__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--sp-3);
  flex-wrap: wrap;
  padding-bottom: var(--sp-3);
  border-bottom: 2px dashed rgba(27, 27, 27, 0.16);
}

.filter__title {
  font-family: var(--font-display);
  font-size: var(--fs-lg);
  font-weight: 800;
}

.filter__en {
  margin-left: 4px;
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.16em;
  color: var(--ink-3);
}

.filter__sub {
  margin-top: 2px;
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.filter__sub strong {
  color: var(--coral-deep);
  font-family: var(--font-mono);
}

.filter__tools {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  flex-wrap: wrap;
}

.filter__views {
  display: flex;
  gap: 4px;
}

.filter__fields {
  display: grid;
  grid-template-columns: minmax(0, 2fr) minmax(0, 1fr) minmax(0, 1fr) minmax(0, 1fr);
  gap: var(--sp-3);
  margin-top: var(--sp-3);
  align-items: end;
}

.filter__tags,
.filter__active {
  display: flex;
  align-items: flex-start;
  gap: var(--sp-2);
  margin-top: var(--sp-3);
}

.filter__active {
  padding-top: var(--sp-3);
  border-top: 2px dashed rgba(27, 27, 27, 0.16);
  flex-wrap: wrap;
}

.filter__tags-label {
  flex: none;
  padding-top: 5px;
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.14em;
  color: var(--ink-3);
}

.filter__tags-list {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}

@media (max-width: 1023px) {
  .filter__fields {
    grid-template-columns: 1fr 1fr;
  }

  .filter__search {
    grid-column: 1 / -1;
  }
}

@media (max-width: 600px) {
  .filter__fields {
    grid-template-columns: 1fr;
  }

  .filter__head {
    gap: var(--sp-2);
  }
}
</style>
