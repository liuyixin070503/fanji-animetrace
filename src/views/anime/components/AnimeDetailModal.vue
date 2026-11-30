<script setup>
/**
 * 番剧详情弹窗（B 负责）
 * 不开新路由：点卡片在当前页弹 BaseModal，Esc / 点遮罩都能关。
 */
import { computed } from 'vue'
import { useRouter } from 'vue-router'
import BaseModal from '../../../components/ui/BaseModal.vue'
import BaseButton from '../../../components/ui/BaseButton.vue'
import BaseBadge from '../../../components/ui/BaseBadge.vue'
import { formatScore, progressText } from '../../../utils/format.js'

const open = defineModel({ type: Boolean, default: false })

const props = defineProps({
  anime: { type: Object, default: null },
  entry: { type: Object, default: null },
})

const emit = defineEmits(['favorite'])
const router = useRouter()

const meta = computed(() => {
  const anime = props.anime
  if (!anime) return []
  return [
    { label: '年份', value: `${anime.year} 年` },
    { label: '类型', value: anime.type },
    { label: '集数', value: `${anime.episodes} 集` },
    { label: '制作', value: anime.studio },
    { label: '参考评分', value: formatScore(anime.externalScore, 1) },
    { label: '热度', value: String(anime.popularity) },
  ]
})

const myProgress = computed(() =>
  props.entry ? progressText(props.entry.progress, props.anime.episodes) : '',
)
const isFav = computed(() => !!(props.entry && props.entry.favorite))

function goJournal() {
  const target = props.entry
    ? { name: 'journal-detail', params: { id: props.entry.id } }
    : { name: 'journal-new', query: { animeId: props.anime.id } }
  open.value = false
  router.push(target)
}
</script>

<template>
  <BaseModal v-model="open" size="lg">
    <template #header>
      <div v-if="anime" class="detail__heading">
        <p class="detail__jp">{{ anime.titleJp }}</p>
        <h2 class="detail__title">{{ anime.title }}</h2>
      </div>
    </template>

    <div v-if="anime" class="detail">
      <div class="detail__poster">
        <img
          :src="anime.cover.src"
          :alt="`${anime.title} 海报`"
          width="600"
          height="840"
          decoding="async"
        />
        <span class="detail__year">{{ anime.year }}</span>
        <span v-if="entry" class="detail__badge">
          <BaseBadge :status="entry.status" />
        </span>
      </div>

      <div class="detail__main">
        <dl class="detail__meta">
          <div v-for="item in meta" :key="item.label" class="detail__meta-row">
            <dt>{{ item.label }}</dt>
            <dd>{{ item.value }}</dd>
          </div>
        </dl>

        <ul class="detail__tags">
          <li v-for="tag in anime.tags" :key="tag">{{ tag }}</li>
        </ul>

        <p class="detail__summary">{{ anime.summary }}</p>

        <div class="detail__mine">
          <h3 class="detail__mine-title">我的手帐</h3>
          <template v-if="entry">
            <p class="detail__line">
              <span class="detail__k">状态</span>
              <BaseBadge :status="entry.status" size="sm" />
            </p>
            <p class="detail__line">
              <span class="detail__k">我的评分</span>
              <strong class="num">{{ formatScore(entry.score, 1) }}</strong>
            </p>
            <p class="detail__line">
              <span class="detail__k">进度</span>
              <span>{{ myProgress }}</span>
            </p>
            <p v-if="entry.review" class="detail__review">「{{ entry.review }}」</p>
          </template>
          <p v-else class="detail__none">
            还没有这部番的手帐，点下面的按钮去记一条。
          </p>
        </div>
      </div>
    </div>

    <template #footer>
      <BaseButton size="sm" variant="ghost" @click="open = false">关闭</BaseButton>
      <BaseButton
        size="sm"
        :variant="isFav ? 'soft' : 'coral'"
        :disabled="!anime"
        @click="emit('favorite', anime)"
      >
        {{ isFav ? '★ 取消收藏' : '☆ 收藏' }}
      </BaseButton>
      <BaseButton size="sm" variant="dark" :disabled="!anime" @click="goJournal">
        {{ entry ? '查看手帐' : '加入手帐' }}
      </BaseButton>
    </template>
  </BaseModal>
</template>

<style scoped>
.detail__heading {
  min-width: 0;
}

.detail__jp {
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.detail__title {
  font-family: var(--font-display);
  font-size: var(--fs-lg);
  font-weight: 800;
  line-height: var(--lh-tight);
}

.detail {
  display: grid;
  grid-template-columns: 220px minmax(0, 1fr);
  gap: var(--sp-4);
}

.detail__poster {
  position: relative;
  align-self: start;
  border: var(--border);
  border-radius: var(--r-sm);
  box-shadow: var(--shadow-hard-sm);
  overflow: hidden;
  background: var(--paper-2);
}

.detail__poster img {
  display: block;
  width: 100%;
  height: auto;
  aspect-ratio: 600 / 840;
  object-fit: cover;
}

.detail__year {
  position: absolute;
  top: var(--sp-2);
  left: var(--sp-2);
  padding: 2px 7px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--sun);
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 700;
}

.detail__badge {
  position: absolute;
  left: var(--sp-2);
  bottom: var(--sp-2);
}

.detail__main {
  min-width: 0;
}

.detail__meta {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 2px var(--sp-3);
  margin: 0;
}

.detail__meta-row {
  display: flex;
  gap: 6px;
  padding: 3px 0;
  border-bottom: 1px dashed rgba(27, 27, 27, 0.14);
  font-size: var(--fs-xs);
}

.detail__meta-row dt {
  flex: none;
  width: 4.5em;
  color: var(--ink-3);
}

.detail__meta-row dd {
  margin: 0;
  font-weight: 700;
  color: var(--ink-2);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.detail__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin: var(--sp-3) 0 0;
  padding: 0;
  list-style: none;
}

.detail__tags li {
  padding: 1px 8px;
  border: 1px solid rgba(27, 27, 27, 0.35);
  border-radius: var(--r-pill);
  background: var(--paper-2);
  font-size: 11px;
  color: var(--ink-2);
}

.detail__summary {
  margin-top: var(--sp-3);
  font-size: var(--fs-sm);
  line-height: 1.85;
  color: var(--ink-2);
}

.detail__mine {
  margin-top: var(--sp-3);
  padding: var(--sp-3);
  border: 2px dashed rgba(27, 27, 27, 0.25);
  border-radius: var(--r-sm);
  background: var(--paper);
}

.detail__mine-title {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.16em;
  color: var(--ink-3);
  margin-bottom: var(--sp-1);
}

.detail__line {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  padding: 2px 0;
  font-size: var(--fs-sm);
}

.detail__k {
  width: 4.5em;
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.detail__review {
  margin-top: var(--sp-2);
  padding-top: var(--sp-2);
  border-top: 2px dashed rgba(27, 27, 27, 0.14);
  font-size: var(--fs-xs);
  line-height: 1.8;
  color: var(--ink-2);
}

.detail__none {
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

@media (max-width: 767px) {
  .detail {
    grid-template-columns: 120px minmax(0, 1fr);
    gap: var(--sp-3);
  }

  .detail__meta {
    grid-template-columns: 1fr;
  }

  .detail__summary {
    grid-column: 1 / -1;
  }
}
</style>
