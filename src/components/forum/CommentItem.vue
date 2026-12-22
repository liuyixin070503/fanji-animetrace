<!--
  单条评论项（D 负责）
  纯展示组件：头像 + 昵称 + 楼主标识 + 时间 + 楼层号 + 保留换行的正文
-->
<script setup>
import { computed } from 'vue'
import { formatDateTime, fromNow, initialOf } from '../../utils/format.js'

const props = defineProps({
  comment: { type: Object, required: true },
  author: { type: Object, default: null },
  floor: { type: Number, default: 1 },
  isOp: { type: Boolean, default: false },
})

const nickname = computed(() => props.author?.nickname || '匿名番友')
const avatarBg = computed(() => props.author?.avatarSeed || 'var(--sun)')
const initial = computed(() => initialOf(nickname.value))
</script>

<template>
  <li class="comment-item">
    <span class="comment-item__avatar" :style="{ background: avatarBg }" aria-hidden="true">
      {{ initial }}
    </span>

    <div class="comment-item__main">
      <header class="comment-item__head">
        <div class="comment-item__who">
          <strong class="comment-item__name">{{ nickname }}</strong>
          <span v-if="isOp" class="comment-item__op">楼主</span>
          <time
            class="comment-item__time"
            :datetime="new Date(comment.createdAt).toISOString()"
            :title="formatDateTime(comment.createdAt)"
          >
            {{ fromNow(comment.createdAt) }}
          </time>
        </div>
        <span class="comment-item__floor">#{{ floor }}</span>
      </header>

      <p class="comment-item__content">{{ comment.content }}</p>
    </div>
  </li>
</template>

<style scoped>
.comment-item {
  display: flex;
  align-items: flex-start;
  gap: var(--sp-3);
  padding: var(--sp-4);
  border: var(--border);
  border-radius: var(--r-md);
  background: var(--paper-3);
  box-shadow: var(--shadow-hard-sm);
}

.comment-item__avatar {
  width: 36px;
  height: 36px;
  flex: none;
  display: grid;
  place-items: center;
  border: var(--border);
  border-radius: 50%;
  font-family: var(--font-display);
  font-weight: 800;
  font-size: var(--fs-sm);
  color: var(--ink);
}

.comment-item__main {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.comment-item__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-2);
}

.comment-item__who {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-2);
  min-width: 0;
}

.comment-item__name {
  font-size: var(--fs-sm);
  font-weight: 800;
  color: var(--ink);
}

.comment-item__op {
  padding: 1px 7px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--sun);
  font-size: 11px;
  font-weight: 800;
  line-height: 1.3;
}

.comment-item__time {
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.comment-item__floor {
  flex: none;
  padding: 2px 8px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--paper-2);
  font-family: var(--font-mono);
  font-size: var(--fs-xs);
  font-weight: 700;
  color: var(--ink-2);
}

.comment-item__content {
  font-size: var(--fs-base);
  line-height: var(--lh-base);
  color: var(--ink);
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

@media (max-width: 640px) {
  .comment-item {
    padding: var(--sp-3);
  }
}
</style>
