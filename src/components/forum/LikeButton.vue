<!--
  点赞按钮（D 负责）
  同一用户只能赞一次，再点取消；状态由父级根据 post.likedBy 计算后传入。
-->
<script setup>
import { computed } from 'vue'

const props = defineProps({
  liked: { type: Boolean, default: false },
  count: { type: Number, default: 0 },
  /** sm（列表卡片内） | md（帖子详情页） */
  size: { type: String, default: 'sm' },
  showLabel: { type: Boolean, default: false },
  disabled: { type: Boolean, default: false },
})

const emit = defineEmits(['toggle'])

const ariaText = computed(() =>
  props.liked ? `取消点赞，当前 ${props.count} 人点赞` : `点赞这篇帖子，当前 ${props.count} 人点赞`,
)
</script>

<template>
  <button
    type="button"
    class="like-btn"
    :class="[`like-btn--${size}`, { 'is-liked': liked }]"
    :disabled="disabled"
    :aria-pressed="liked"
    :aria-label="ariaText"
    @click.stop="emit('toggle')"
  >
    <span class="like-btn__icon" aria-hidden="true">{{ liked ? '♥' : '♡' }}</span>
    <span v-if="showLabel" class="like-btn__text">{{ liked ? '已赞' : '点赞' }}</span>
    <span class="like-btn__count">{{ count }}</span>
  </button>
</template>

<style scoped>
.like-btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  border: var(--border);
  border-radius: var(--r-pill);
  background: var(--paper-3);
  color: var(--ink);
  box-shadow: var(--shadow-hard-sm);
  font-weight: 700;
  line-height: 1;
  white-space: nowrap;
  transition:
    transform var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease),
    background-color var(--dur-fast) var(--ease);
}

.like-btn--sm {
  min-height: 34px;
  padding: 5px 12px;
  font-size: var(--fs-xs);
}

.like-btn--md {
  min-height: 44px;
  padding: 8px 18px;
  font-size: var(--fs-base);
}

.like-btn:hover:not(:disabled) {
  transform: translate(-1px, -1px);
  box-shadow: 3px 3px 0 var(--ink);
  background: var(--pink-soft);
}

.like-btn:active:not(:disabled) {
  transform: translate(1px, 1px);
  box-shadow: none;
}

.like-btn.is-liked {
  background: var(--pink-soft);
  border-color: var(--ink);
}

.like-btn__icon {
  font-size: 1.15em;
  line-height: 1;
  color: var(--ink-2);
  transition: transform var(--dur-fast) var(--ease);
}

.like-btn.is-liked .like-btn__icon {
  color: var(--coral-deep);
  transform: scale(1.12);
}

.like-btn__count {
  font-family: var(--font-mono);
  font-variant-numeric: tabular-nums;
}

.like-btn:disabled {
  opacity: 0.55;
  cursor: not-allowed;
  box-shadow: none;
}

@media (max-width: 767px) {
  .like-btn--sm {
    min-height: 38px;
    padding: 6px 13px;
  }
}

@media (prefers-reduced-motion: reduce) {
  .like-btn:hover:not(:disabled),
  .like-btn:active:not(:disabled),
  .like-btn.is-liked .like-btn__icon {
    transform: none;
  }
}
</style>
