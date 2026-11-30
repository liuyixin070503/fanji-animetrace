<script setup>
/**
 * 海报卡（B 负责）
 * 墙上和列表里是同一个组件、同一份 DOM：父级给 .wall 加 .is-list 就变横排，
 * 不重新取数、不销毁重建。
 * 封面只放图片，年份/类型/评分/状态都排进信息区——占位海报上本来就印了年份，
 * 叠在图上会打架，换成真海报也不会撞。
 */
import { computed } from 'vue'
import BaseBadge from '../../../components/ui/BaseBadge.vue'
import { formatScore, progressText } from '../../../utils/format.js'

const props = defineProps({
  anime: { type: Object, required: true },
  entry: { type: Object, default: null },
  keyword: { type: String, default: '' },
})

const emit = defineEmits(['open', 'favorite'])

function escapeHtml(text) {
  return String(text).replace(
    /[&<>"']/g,
    (ch) => ({ '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;' })[ch],
  )
}

const markedTitle = computed(() => {
  const safe = escapeHtml(props.anime.title)
  const words = props.keyword
    .trim()
    .split(/\s+/)
    .filter(Boolean)
    .map((word) => word.replace(/[.*+?^${}()|[\]\\]/g, '\\$&'))
  if (!words.length) return safe
  return safe.replace(new RegExp(`(${words.join('|')})`, 'gi'), '<mark>$1</mark>')
})

const scoreText = computed(() => formatScore(props.anime.externalScore, 1))
const metaText = computed(() => `${props.anime.year} · ${props.anime.type} · ${props.anime.episodes} 集`)
const isFav = computed(() => !!(props.entry && props.entry.favorite))

const mineText = computed(() => {
  if (!props.entry) return `还没记手帐 · ${props.anime.episodes} 集`
  const score = props.entry.score === null || props.entry.score === undefined ? '未打分' : `${formatScore(props.entry.score, 1)} 分`
  return `${score} · ${progressText(props.entry.progress, props.anime.episodes)}`
})

function onOpen() {
  emit('open', props.anime)
}

function onKey(event) {
  if (event.key === 'Enter' || event.key === ' ') {
    event.preventDefault()
    onOpen()
  }
}
</script>

<template>
  <article
    class="card"
    :class="{ 'is-tracked': !!entry }"
    role="button"
    tabindex="0"
    :aria-label="`查看 ${anime.title} 详情`"
    @click="onOpen"
    @keydown="onKey"
  >
    <div class="card__cover">
      <img
        class="card__img"
        :src="anime.cover.src"
        :alt="`${anime.title} 海报`"
        width="600"
        height="840"
        loading="lazy"
        decoding="async"
      />
    </div>

    <div class="card__body">
      <div class="card__head">
        <span class="card__dot" :style="{ background: anime.accent }" aria-hidden="true"></span>
        <h3 class="card__title" v-html="markedTitle"></h3>
        <div class="card__side">
          <span class="card__score" :title="`参考评分 ${scoreText}`">★ {{ scoreText }}</span>
          <button
            type="button"
            class="card__fav"
            :class="{ 'is-on': isFav }"
            :aria-pressed="isFav"
            :aria-label="isFav ? `取消收藏 ${anime.title}` : `收藏 ${anime.title}`"
            @click.stop="emit('favorite', anime)"
          >
            {{ isFav ? '★' : '☆' }}
          </button>
        </div>
      </div>

      <p class="card__jp">{{ anime.titleJp }}</p>
      <p class="card__meta">{{ metaText }}</p>
      <p class="card__brief">{{ anime.summary }}</p>

      <ul class="card__tags">
        <li v-for="tag in anime.tags.slice(0, 3)" :key="tag">{{ tag }}</li>
        <li v-if="anime.tags.length > 3" class="card__tags-more">+{{ anime.tags.length - 3 }}</li>
      </ul>

      <p class="card__mine">
        <BaseBadge v-if="entry" :status="entry.status" size="sm" />
        <span>{{ mineText }}</span>
      </p>
    </div>
  </article>
</template>

<style scoped>
.card {
  position: relative;
  display: grid;
  grid-template-rows: auto 1fr;
  background: var(--paper-3);
  border: var(--border);
  border-radius: var(--r-md);
  box-shadow: var(--shadow-hard-sm);
  overflow: hidden;
  cursor: pointer;
  transition:
    transform var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease);
}

/* 强调色来自 seed 的 accent（值就是设计 token 的色），做成标题前的色块 */
.card__dot {
  flex: none;
  width: 9px;
  height: 9px;
  margin-top: 5px;
  border: 1.5px solid var(--ink);
  border-radius: 2px;
}

.card:hover,
.card:focus-visible {
  transform: translate(-2px, -2px);
  box-shadow: var(--shadow-hard);
}

.card:focus-visible {
  outline: 3px solid var(--coral);
  outline-offset: 2px;
}

.card__cover {
  background: var(--paper-2);
  border-bottom: var(--bw) solid var(--ink);
}

.card__img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 600 / 840;
  object-fit: cover;
}

.card__body {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: var(--sp-3);
}

.card__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--sp-2);
}

.card__title {
  flex: 1;
  min-width: 0;
  font-family: var(--font-display);
  font-size: var(--fs-md);
  font-weight: 800;
  line-height: var(--lh-tight);
}

.card__title :deep(mark) {
  background: var(--sun);
  color: inherit;
  padding: 0 1px;
}

.card__side {
  flex: none;
  display: flex;
  align-items: center;
  gap: 6px;
}

.card__score {
  font-family: var(--font-mono);
  font-size: var(--fs-xs);
  font-weight: 700;
  color: var(--coral-deep);
  white-space: nowrap;
}

.card__fav {
  width: 26px;
  height: 26px;
  display: grid;
  place-items: center;
  border: 1.5px solid var(--ink);
  border-radius: 50%;
  background: var(--paper-3);
  font-size: 13px;
  line-height: 1;
  color: var(--ink);
  cursor: pointer;
  transition: background-color var(--dur-fast) var(--ease);
}

.card__fav:hover {
  background: var(--sun);
}

.card__fav.is-on {
  background: var(--coral);
  color: var(--paper-3);
}

.card__jp {
  font-size: var(--fs-xs);
  color: var(--ink-3);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.card__meta {
  font-family: var(--font-mono);
  font-size: 11px;
  color: var(--ink-3);
}

/* 简介只在列表视图露出来，墙上太占地方 */
.card__brief {
  display: none;
}

.card__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  margin-top: 2px;
  padding: 0;
  list-style: none;
}

.card__tags li {
  padding: 1px 7px;
  border: 1px solid rgba(27, 27, 27, 0.35);
  border-radius: var(--r-pill);
  background: var(--paper-2);
  font-size: 11px;
  color: var(--ink-2);
}

.card__tags-more {
  background: transparent;
  border-style: dashed;
}

.card__mine {
  display: flex;
  align-items: center;
  gap: 6px;
  flex-wrap: wrap;
  margin-top: auto;
  padding-top: var(--sp-2);
  border-top: 2px dashed rgba(27, 27, 27, 0.14);
  font-size: 11px;
  color: var(--ink-3);
}

.card__mine :deep(.badge) {
  font-size: 10px;
  padding: 2px 7px;
}

/* 窄屏：两列并排时信息区只有 160px，标题和评分各让一步，别把番名挤成两行 */
@media (max-width: 767px) {
  .card__body {
    gap: 2px;
    padding: var(--sp-2);
  }

  .card__title {
    font-size: var(--fs-base);
  }

  /* 手机两列太窄，色块让位给番名 */
  .card__dot {
    display: none;
  }

  .card__score {
    font-size: 10px;
  }

  .card__fav {
    width: 22px;
    height: 22px;
    font-size: 11px;
  }

  .card__mine {
    padding-top: 6px;
  }
}
</style>
