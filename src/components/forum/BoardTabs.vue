<!--
  论坛板块切换栏（D 负责）
  纯展示与事件组件：收 modelValue 与板块计数列表，点击抛出 update:modelValue，不直连 db。
-->
<script setup>
const props = defineProps({
  /** 空串 '' 代表「全部」，其余对应 BOARDS 枚举值 */
  modelValue: { type: String, default: '' },
  /** [{ value: string, label: string, count: number }] */
  boards: { type: Array, default: () => [] },
})

const emit = defineEmits(['update:modelValue'])

const TONE_MAP = {
  '': 'var(--coral)',
  讨论: 'var(--sky)',
  求推荐: 'var(--sun)',
  吐槽: 'var(--pink)',
  '资源/情报': 'var(--mint)',
}

function dotColor(value) {
  return TONE_MAP[value] || 'var(--mint)'
}

function selectBoard(value) {
  if (value !== props.modelValue) {
    emit('update:modelValue', value)
  }
}
</script>

<template>
  <div class="board-tabs" role="tablist" aria-label="论坛板块筛选">
    <button
      v-for="item in boards"
      :key="item.value || 'all'"
      type="button"
      role="tab"
      class="board-tab"
      :class="{ 'is-active': modelValue === item.value }"
      :aria-selected="modelValue === item.value"
      @click="selectBoard(item.value)"
    >
      <span
        class="board-tab__dot"
        :style="{ background: dotColor(item.value) }"
        aria-hidden="true"
      ></span>
      <span class="board-tab__label">{{ item.label }}</span>
      <span class="board-tab__count">{{ item.count }}</span>
    </button>
  </div>
</template>

<style scoped>
.board-tabs {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  gap: var(--sp-2);
}

.board-tab {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  min-height: 40px;
  padding: 6px 14px;
  border: var(--border);
  border-radius: var(--r-pill);
  background: var(--paper-3);
  color: var(--ink);
  box-shadow: var(--shadow-hard-sm);
  font-size: var(--fs-sm);
  font-weight: 700;
  line-height: 1;
  white-space: nowrap;
  transition:
    transform var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease),
    background-color var(--dur-fast) var(--ease);
}

.board-tab:hover {
  transform: translate(-1px, -1px);
  box-shadow: 3px 3px 0 var(--ink);
  background: var(--paper-2);
}

.board-tab:active {
  transform: translate(1px, 1px);
  box-shadow: none;
}

.board-tab.is-active {
  background: var(--sun);
  color: var(--ink);
  box-shadow: var(--shadow-hard-sm);
}

.board-tab.is-active:hover {
  background: var(--sun);
}

.board-tab__dot {
  width: 9px;
  height: 9px;
  border: 1.5px solid var(--ink);
  border-radius: 50%;
  flex: none;
}

.board-tab__count {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 20px;
  height: 20px;
  padding: 0 6px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--paper-3);
  font-family: var(--font-mono);
  font-size: var(--fs-xs);
  font-variant-numeric: tabular-nums;
}

.board-tab.is-active .board-tab__count {
  background: var(--ink);
  color: var(--paper);
}

@media (max-width: 767px) {
  .board-tabs {
    flex-wrap: nowrap;
    overflow-x: auto;
    padding-bottom: var(--sp-1);
    max-width: 100%;
  }

  .board-tab {
    min-height: 44px;
    padding: 8px 14px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .board-tab:hover,
  .board-tab:active {
    transform: none;
  }
}
</style>
