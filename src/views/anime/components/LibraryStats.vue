<script setup>
/**
 * 顶部四张统计卡（B 负责）
 * 数字全部来自 useStats()，不在这里自己算，保证和手帐页、个人中心同口径。
 */
import { computed } from 'vue'
import { useStats } from '../../../composables/useStats.js'
import { formatScore } from '../../../utils/format.js'

const { stats } = useStats()

const cards = computed(() => {
  const s = stats.value
  return [
    {
      key: 'fav',
      label: '收藏',
      value: s.favorite,
      unit: '部',
      note: `手帐里一共 ${s.total} 条记录`,
      tone: 'sun',
      icon: '★',
    },
    {
      key: 'avg',
      label: '平均评分',
      value: formatScore(s.avgScore, 1),
      unit: '',
      note: s.scoredCount ? `已打分 ${s.scoredCount} 部` : '还没打过分',
      tone: 'mint',
      icon: '✦',
    },
    {
      key: 'watched',
      label: '已看完',
      value: s.watched,
      unit: '部',
      note: `${s.watchedEpisodes} 集 · 约 ${s.watchedHours} 小时`,
      tone: 'pink',
      icon: '✓',
    },
    {
      key: 'watching',
      label: '正在追',
      value: s.watching,
      unit: '部',
      note: `想看 ${s.want} 部 · 搁置 ${s.hold} 部`,
      tone: 'sky',
      icon: '▶',
    },
  ]
})
</script>

<template>
  <section class="stats" aria-label="我的追番统计">
    <article v-for="card in cards" :key="card.key" class="stat" :class="`stat--${card.tone}`">
      <span class="stat__icon" aria-hidden="true">{{ card.icon }}</span>
      <p class="stat__label">{{ card.label }}</p>
      <p class="stat__value">
        {{ card.value }}<span v-if="card.unit" class="stat__unit">{{ card.unit }}</span>
      </p>
      <p class="stat__note">{{ card.note }}</p>
    </article>
  </section>
</template>

<style scoped>
.stats {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--sp-4);
}

.stat {
  position: relative;
  padding: var(--sp-4);
  border: var(--border);
  border-radius: var(--r-md);
  box-shadow: var(--shadow-hard-sm);
  background: var(--paper-3);
}

.stat--sun {
  background: var(--sun-soft);
}
.stat--mint {
  background: var(--mint-soft);
}
.stat--pink {
  background: var(--pink-soft);
}
.stat--sky {
  background: var(--sky-soft);
}

.stat__icon {
  position: absolute;
  top: var(--sp-3);
  right: var(--sp-3);
  font-family: var(--font-display);
  font-size: 18px;
  color: rgba(27, 27, 27, 0.28);
}

.stat__label {
  font-family: var(--font-mono);
  font-size: 10px;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--ink-3);
}

.stat__value {
  margin-top: var(--sp-1);
  font-family: var(--font-display);
  font-size: var(--fs-2xl);
  font-weight: 800;
  line-height: 1.05;
  color: var(--ink);
}

.stat__unit {
  margin-left: 2px;
  font-family: var(--font-sans);
  font-size: var(--fs-sm);
  font-weight: 700;
  color: var(--ink-2);
}

.stat__note {
  margin-top: var(--sp-2);
  font-size: var(--fs-xs);
  color: var(--ink-3);
  line-height: 1.5;
}

@media (max-width: 1023px) {
  .stats {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  .stats {
    gap: var(--sp-2);
  }

  .stat {
    padding: var(--sp-3);
  }

  .stat__value {
    font-size: var(--fs-xl);
  }

  .stat__note {
    font-size: 11px;
  }
}
</style>
