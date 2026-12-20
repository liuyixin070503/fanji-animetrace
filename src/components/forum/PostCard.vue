<!--
  帖子列表卡片（D 负责）
  信息层级：作者头像 + 昵称 + 发布时间 + 板块标签 → 标题 → 两行摘要 → 关联番剧胶囊 → 点赞/评论/热度/最后回复
-->
<script setup>
import { computed, ref } from 'vue'
import { formatDateTime, fromNow, initialOf } from '../../utils/format.js'
import LikeButton from './LikeButton.vue'

const props = defineProps({
  post: { type: Object, required: true },
  author: { type: Object, default: null },
  anime: { type: Object, default: null },
  commentCount: { type: Number, default: 0 },
  heat: { type: Number, default: 0 },
  lastReplyAt: { type: Number, default: 0 },
  liked: { type: Boolean, default: false },
})

const emit = defineEmits(['open', 'like', 'select-board'])

const coverBroken = ref(false)

const BOARD_CLASS = {
  讨论: 'is-discuss',
  求推荐: 'is-ask',
  吐槽: 'is-rant',
  '资源/情报': 'is-info',
}

const authorName = computed(() => props.author?.nickname || '匿名番友')
const avatarBg = computed(() => props.author?.avatarSeed || 'var(--sun)')
const avatarInitial = computed(() => initialOf(authorName.value))
const boardCls = computed(() => BOARD_CLASS[props.post.board] || 'is-discuss')

const replyLabel = computed(() =>
  props.commentCount > 0 && props.lastReplyAt
    ? `最后回复 ${fromNow(props.lastReplyAt)}`
    : '还没有回复 · 抢沙发',
)

function handleCardClick() {
  emit('open', props.post.id)
}
</script>

<template>
  <article class="post-card paper" @click="handleCardClick">
    <header class="post-card__head">
      <div class="post-card__author">
        <span class="post-card__avatar" :style="{ background: avatarBg }" aria-hidden="true">
          {{ avatarInitial }}
        </span>
        <div class="post-card__who">
          <span class="post-card__name">{{ authorName }}</span>
          <time
            class="post-card__time"
            :datetime="new Date(post.createdAt).toISOString()"
            :title="formatDateTime(post.createdAt)"
          >
            发布于 {{ fromNow(post.createdAt) }}
          </time>
        </div>
      </div>

      <button
        type="button"
        class="post-card__board"
        :class="boardCls"
        :aria-label="`筛选板块：${post.board}`"
        @click.stop="emit('select-board', post.board)"
      >
        # {{ post.board }}
      </button>
    </header>

    <h2 class="post-card__title">
      <RouterLink
        :to="{ name: 'forum-detail', params: { id: post.id } }"
        class="post-card__link"
        @click.stop
      >
        {{ post.title }}
      </RouterLink>
    </h2>

    <p class="post-card__excerpt clamp-2">{{ post.content }}</p>

    <div v-if="anime" class="post-card__anime">
      <span class="post-card__anime-thumb" aria-hidden="true">
        <img
          v-if="anime.cover?.src && !coverBroken"
          :src="anime.cover.src"
          :alt="`${anime.title} 海报`"
          loading="lazy"
          @error="coverBroken = true"
        />
        <span v-else class="post-card__anime-fallback">{{ initialOf(anime.title) }}</span>
      </span>
      <span class="post-card__anime-label">关联番剧</span>
      <strong class="post-card__anime-title">《{{ anime.title }}》</strong>
    </div>

    <footer class="post-card__foot">
      <div class="post-card__stats">
        <LikeButton
          :liked="liked"
          :count="post.likedBy ? post.likedBy.length : 0"
          size="sm"
          @toggle="emit('like', post.id)"
        />

        <span class="post-card__pill" :aria-label="`共 ${commentCount} 条评论`">
          <span aria-hidden="true">💬</span>
          <span class="mono">{{ commentCount }}</span>
        </span>

        <span
          class="post-card__pill post-card__pill--heat"
          :title="`热度 = 点赞(${post.likedBy ? post.likedBy.length : 0})×2 + 评论(${commentCount})×3`"
        >
          <span aria-hidden="true">🔥</span>
          <span>热度</span>
          <span class="mono">{{ heat }}</span>
        </span>
      </div>

      <span class="post-card__reply">{{ replyLabel }}</span>
    </footer>
  </article>
</template>

<style scoped>
.post-card {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  padding: var(--sp-5);
  cursor: pointer;
  transition:
    transform var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease),
    background-color var(--dur-fast) var(--ease);
}

.post-card:hover {
  transform: translate(-2px, -2px);
  box-shadow: var(--shadow-hard-lg);
}

.post-card__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-3);
}

.post-card__author {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  min-width: 0;
}

.post-card__avatar {
  width: 38px;
  height: 38px;
  flex: none;
  display: grid;
  place-items: center;
  border: var(--border);
  border-radius: 50%;
  box-shadow: var(--shadow-hard-sm);
  font-family: var(--font-display);
  font-weight: 800;
  font-size: var(--fs-base);
  color: var(--ink);
}

.post-card__who {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

.post-card__name {
  font-size: var(--fs-sm);
  font-weight: 800;
  color: var(--ink);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.post-card__time {
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.post-card__board {
  flex: none;
  padding: 4px 12px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  font-size: var(--fs-xs);
  font-weight: 800;
  color: var(--ink);
  background: var(--sky-soft);
  transition: transform var(--dur-fast) var(--ease);
}

.post-card__board:hover {
  transform: translateY(-1px);
}

.post-card__board.is-discuss {
  background: var(--sky-soft);
}

.post-card__board.is-ask {
  background: var(--sun-soft);
}

.post-card__board.is-rant {
  background: var(--pink-soft);
}

.post-card__board.is-info {
  background: var(--mint-soft);
}

.post-card__title {
  font-family: var(--font-display);
  font-size: var(--fs-lg);
  line-height: 1.38;
  overflow-wrap: anywhere;
}

.post-card__link {
  color: var(--ink);
  text-decoration: none;
}

.post-card__link:hover {
  color: var(--coral-deep);
  text-decoration: underline;
  text-underline-offset: 4px;
}

.post-card__excerpt {
  color: var(--ink-2);
  font-size: var(--fs-base);
  line-height: var(--lh-base);
  overflow-wrap: anywhere;
}

.post-card__anime {
  align-self: flex-start;
  display: inline-flex;
  align-items: center;
  gap: var(--sp-2);
  max-width: 100%;
  padding: 4px 12px 4px 6px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--paper-2);
  font-size: var(--fs-xs);
}

.post-card__anime-thumb {
  width: 22px;
  height: 22px;
  flex: none;
  border: 1px solid var(--ink);
  border-radius: 50%;
  overflow: hidden;
  background: var(--cream);
  display: grid;
  place-items: center;
}

.post-card__anime-thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.post-card__anime-fallback {
  font-size: 11px;
  font-weight: 800;
}

.post-card__anime-label {
  color: var(--ink-3);
  white-space: nowrap;
}

.post-card__anime-title {
  color: var(--ink);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.post-card__foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-3);
  margin-top: var(--sp-1);
  padding-top: var(--sp-3);
  border-top: var(--border-soft);
}

.post-card__stats {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.post-card__pill {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  min-height: 34px;
  padding: 5px 11px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--paper-2);
  font-size: var(--fs-xs);
  font-weight: 700;
  color: var(--ink-2);
}

.post-card__pill--heat {
  background: var(--sun-soft);
  color: var(--ink);
}

.post-card__reply {
  font-size: var(--fs-xs);
  color: var(--ink-3);
  white-space: nowrap;
}

@media (max-width: 767px) {
  .post-card {
    padding: var(--sp-4);
  }

  .post-card__title {
    font-size: var(--fs-md);
  }

  .post-card__foot {
    align-items: flex-start;
    flex-direction: column;
    gap: var(--sp-2);
  }
}

@media (prefers-reduced-motion: reduce) {
  .post-card:hover,
  .post-card__board:hover {
    transform: none;
  }
}
</style>
