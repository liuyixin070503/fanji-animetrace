<script setup>
import { computed, reactive, ref } from 'vue'
import { useRouter } from 'vue-router'
import * as db from '../../data/db.js'
import { useStats } from '../../composables/useStats.js'
import { useToast } from '../../composables/useToast.js'
import { useSessionStore } from '../../stores/session.js'
import { formatDate, formatScore, initialOf } from '../../utils/format.js'
import BaseButton from '../../components/ui/BaseButton.vue'
import BaseInput from '../../components/ui/BaseInput.vue'
import BaseModal from '../../components/ui/BaseModal.vue'
import BaseTextarea from '../../components/ui/BaseTextarea.vue'
import ConfirmDialog from '../../components/ui/ConfirmDialog.vue'

const AVATAR_COLORS = ['sun', 'coral', 'mint', 'sky', 'pink', 'lilac']
const DONUT_RADIUS = 48
const DONUT_CIRCUMFERENCE = 2 * Math.PI * DONUT_RADIUS

const router = useRouter()
const session = useSessionStore()
const toast = useToast()
const { stats } = useStats()

const editOpen = ref(false)
const resetOpen = ref(false)
const saving = ref(false)
const resetting = ref(false)
const form = reactive({ nickname: '', bio: '', avatarSeed: '' })
const errors = reactive({ nickname: '', bio: '' })

const user = computed(() => {
  void db.dbTick.value
  return db.getUser(session.userId) || session.user
})

const statCards = computed(() => [
  {
    label: '追番总数',
    value: stats.value.total,
    note: `${stats.value.favorite} 部已收藏`,
    tone: 'sun',
  },
  {
    label: '已经看完',
    value: stats.value.watched,
    note: `${stats.value.watchedEpisodes} 集 · 约 ${stats.value.watchedHours} 小时`,
    tone: 'mint',
  },
  {
    label: '平均评分',
    value: formatScore(stats.value.avgScore),
    note: `${stats.value.scoredCount} 条有效评分`,
    tone: 'coral',
  },
  {
    label: '论坛发帖',
    value: stats.value.postCount,
    note: `收到 ${stats.value.likesReceived} 个赞`,
    tone: 'sky',
  },
])

const donutSegments = computed(() => {
  let offset = 0
  return stats.value.statusDistribution.map((item) => {
    const fraction = stats.value.total ? item.count / stats.value.total : 0
    const length = fraction * DONUT_CIRCUMFERENCE
    const segment = {
      ...item,
      dasharray: `${length} ${DONUT_CIRCUMFERENCE - length}`,
      dashoffset: -offset,
    }
    offset += length
    return segment
  })
})

const scoreMax = computed(() =>
  Math.max(1, ...stats.value.scoreBuckets.map((bucket) => bucket.count)),
)

function scoreHeight(count) {
  if (!count) return '0%'
  return `${Math.max(16, Math.round((count / scoreMax.value) * 100))}%`
}

function tagWidth(count) {
  if (!stats.value.tagMax) return '0%'
  return `${Math.round((count / stats.value.tagMax) * 100)}%`
}

function heatLevel(count) {
  if (!count || !stats.value.heatMax) return 0
  return Math.max(1, Math.ceil((count / stats.value.heatMax) * 4))
}

function openEditor() {
  form.nickname = user.value?.nickname || ''
  form.bio = user.value?.bio || ''
  form.avatarSeed = user.value?.avatarSeed || 'var(--sun)'
  errors.nickname = ''
  errors.bio = ''
  editOpen.value = true
}

function validateProfile() {
  const nickname = form.nickname.trim()
  const bio = form.bio.trim()
  errors.nickname = !nickname
    ? '请填写昵称'
    : nickname.length < 2
      ? '昵称至少 2 个字'
      : nickname.length > 12
        ? '昵称最多 12 个字'
        : ''
  errors.bio = bio.length > 40 ? '个人简介最多 40 个字' : ''
  return !errors.nickname && !errors.bio
}

function saveProfile() {
  if (!validateProfile()) return
  saving.value = true
  const updated = db.updateUser({
    nickname: form.nickname,
    bio: form.bio,
    avatarSeed: form.avatarSeed,
  })
  saving.value = false

  if (!updated) {
    toast.error('资料保存失败，请重新登录后再试')
    return
  }
  session.sync()
  editOpen.value = false
  toast.success('个人资料已更新')
}

function resetDemoData() {
  resetting.value = true
  db.resetAll()
  session.sync()
  resetting.value = false
  resetOpen.value = false
  toast.success('演示数据已恢复，请重新登录')
  router.replace('/login')
}
</script>

<template>
  <main class="container page profile">
    <header class="profile__hero">
      <div>
        <p class="profile__eyebrow">MY ANIME FOOTPRINT</p>
        <h1 class="profile__title">个人中心</h1>
        <p class="profile__lead">从每一条手帐里，看见自己的观看轨迹。</p>
      </div>
    </header>

    <section class="profile-card" aria-labelledby="profile-name">
      <div
        class="profile-card__avatar"
        :style="{ backgroundColor: user?.avatarSeed || 'var(--sun)' }"
        aria-hidden="true"
      >
        {{ initialOf(user?.nickname) }}
      </div>
      <div class="profile-card__body">
        <p class="profile-card__account">@{{ user?.username }}</p>
        <h2 id="profile-name">{{ user?.nickname }}</h2>
        <p class="profile-card__bio">{{ user?.bio || '还没有写个人简介。' }}</p>
        <div class="profile-card__meta">
          <span>加入于 {{ formatDate(user?.joinedAt) }}</span>
          <span>{{ stats.total }} 条手帐记录</span>
        </div>
      </div>
      <BaseButton variant="soft" size="sm" @click="openEditor">编辑资料</BaseButton>
    </section>

    <section class="stat-grid" aria-label="个人统计概览">
      <article
        v-for="card in statCards"
        :key="card.label"
        class="stat-card paper"
        :class="`stat-card--${card.tone}`"
      >
        <span>{{ card.label }}</span>
        <strong class="num">{{ card.value }}</strong>
        <small>{{ card.note }}</small>
      </article>
    </section>

    <section class="chart-grid">
      <article class="chart-card status-chart">
        <header class="chart-card__head">
          <div>
            <p>STATUS MIX</p>
            <h2>观看状态分布</h2>
          </div>
          <span>共 {{ stats.total }} 部</span>
        </header>
        <div class="status-chart__body">
          <div class="donut" role="img" :aria-label="`观看状态分布，共 ${stats.total} 部`">
            <svg viewBox="0 0 120 120" aria-hidden="true">
              <circle class="donut__track" cx="60" cy="60" :r="DONUT_RADIUS" />
              <circle
                v-for="segment in donutSegments"
                :key="segment.status"
                class="donut__segment"
                cx="60"
                cy="60"
                :r="DONUT_RADIUS"
                :stroke="`var(${segment.token})`"
                :stroke-dasharray="segment.dasharray"
                :stroke-dashoffset="segment.dashoffset"
              />
            </svg>
            <div class="donut__center">
              <strong class="num">{{ stats.total }}</strong>
              <span>部动画</span>
            </div>
          </div>
          <ul class="status-legend">
            <li v-for="item in stats.statusDistribution" :key="item.status">
              <i :style="{ backgroundColor: `var(${item.token})` }"></i>
              <span>{{ item.label }}</span>
              <strong class="num">{{ item.count }}</strong>
              <small>{{ item.percent }}%</small>
            </li>
          </ul>
        </div>
      </article>

      <article class="chart-card score-chart">
        <header class="chart-card__head">
          <div>
            <p>SCORE RANGE</p>
            <h2>评分分布</h2>
          </div>
          <span>均分 {{ formatScore(stats.avgScore) }}</span>
        </header>
        <div class="score-bars" role="img" aria-label="6 至 10 分的评分分布柱图">
          <div v-for="bucket in stats.scoreBuckets" :key="bucket.label" class="score-bar">
            <div class="score-bar__plot">
              <strong class="num">{{ bucket.count }}</strong>
              <i :style="{ height: scoreHeight(bucket.count) }"></i>
            </div>
            <span>{{ bucket.label }}</span>
          </div>
        </div>
        <p v-if="!stats.scoredCount" class="chart-card__empty">给手帐打分后，这里会长出柱状图。</p>
        <p v-else class="chart-card__note">展示 6–10 分；低于 6 分的记录仍计入平均分。</p>
      </article>

      <article class="chart-card tag-chart">
        <header class="chart-card__head">
          <div>
            <p>TOP TAGS</p>
            <h2>标签偏好</h2>
          </div>
          <span>最多显示 6 项</span>
        </header>
        <div v-if="stats.tagPreference.length" class="tag-bars">
          <div v-for="item in stats.tagPreference" :key="item.tag" class="tag-bar">
            <div class="tag-bar__label">
              <span>{{ item.tag }}</span>
              <strong class="num">{{ item.count }}</strong>
            </div>
            <div class="tag-bar__track">
              <i :style="{ width: tagWidth(item.count) }"></i>
            </div>
          </div>
        </div>
        <p v-else class="chart-card__empty">手帐里的标签会汇成你的口味画像。</p>
      </article>

      <article class="chart-card heat-chart">
        <header class="chart-card__head">
          <div>
            <p>MONTHLY TRACE</p>
            <h2>{{ stats.year }} 月度记录</h2>
          </div>
          <span>每格代表一周</span>
        </header>
        <div class="heatmap" role="img" :aria-label="`${stats.year} 年月度手帐更新热力图`">
          <div v-for="month in stats.months" :key="month.month" class="heatmap__month">
            <div class="heatmap__cells">
              <i
                v-for="(count, index) in month.weeks"
                :key="index"
                :class="`is-level-${heatLevel(count)}`"
                :title="`${month.month} 月第 ${index + 1} 周：${count} 条`"
              ></i>
            </div>
            <span>{{ month.month }}月</span>
          </div>
        </div>
        <div class="heatmap__legend" aria-hidden="true">
          <span>少</span>
          <i class="is-level-0"></i><i class="is-level-1"></i><i class="is-level-2"></i
          ><i class="is-level-3"></i><i class="is-level-4"></i>
          <span>多</span>
        </div>
      </article>
    </section>

    <section class="data-panel">
      <div>
        <p>LOCAL DATA</p>
        <h2>演示数据管理</h2>
        <span>清除当前浏览器内的账号、手帐、帖子与评论，并恢复项目初始数据。</span>
      </div>
      <BaseButton variant="danger" size="sm" @click="resetOpen = true">重置演示数据</BaseButton>
    </section>

    <BaseModal v-model="editOpen" title="编辑个人资料" size="sm">
      <form id="profile-form" class="profile-form" novalidate @submit.prevent="saveProfile">
        <fieldset>
          <legend>头像颜色</legend>
          <div class="avatar-options">
            <label v-for="color in AVATAR_COLORS" :key="color">
              <input
                v-model="form.avatarSeed"
                type="radio"
                name="avatar-color"
                :value="`var(--${color})`"
                :aria-label="`头像颜色 ${color}`"
              />
              <span :style="{ backgroundColor: `var(--${color})` }">{{
                initialOf(form.nickname)
              }}</span>
            </label>
          </div>
        </fieldset>
        <BaseInput
          v-model="form.nickname"
          id="profile-nickname"
          label="昵称"
          placeholder="2–12 个字"
          maxlength="12"
          :error="errors.nickname"
          required
          @blur="validateProfile"
        />
        <BaseTextarea
          v-model="form.bio"
          id="profile-bio"
          label="个人简介"
          placeholder="写一句喜欢动画的理由"
          :rows="3"
          :maxlength="40"
          :error="errors.bio"
          @blur="validateProfile"
        />
      </form>
      <template #footer>
        <BaseButton variant="soft" size="sm" @click="editOpen = false">取消</BaseButton>
        <BaseButton form="profile-form" type="submit" size="sm" :loading="saving">
          保存资料
        </BaseButton>
      </template>
    </BaseModal>

    <ConfirmDialog
      v-model="resetOpen"
      title="重置全部演示数据？"
      message="当前浏览器中的账号、手帐、帖子和评论都会被清除，并恢复为初始种子数据。此操作不可撤销，完成后需要重新登录。"
      confirm-text="确认重置"
      :loading="resetting"
      danger
      @confirm="resetDemoData"
    />
  </main>
</template>

<style scoped>
.profile {
  display: grid;
  gap: var(--sp-6);
}

.profile__hero {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: var(--sp-5);
  padding: var(--sp-5) 0;
  border-bottom: 3px solid var(--ink);
}

.profile__eyebrow,
.chart-card__head p,
.data-panel p {
  margin: 0 0 var(--sp-2);
  font-family: var(--font-mono);
  font-size: var(--fs-xs);
  font-weight: 700;
  letter-spacing: 0.12em;
  color: var(--ink-2);
}

.profile__title {
  margin: 0 0 var(--sp-3);
  font-family: var(--font-display);
  font-size: var(--fs-2xl);
}

.profile__lead {
  max-width: 560px;
  margin: 0;
  color: var(--ink-2);
}

.profile__hero-stamp {
  flex: none;
  width: 112px;
  aspect-ratio: 1;
  display: grid;
  place-content: center;
  text-align: center;
  border: 3px double var(--ink);
  border-radius: 50%;
  transform: rotate(5deg);
  background: var(--paper-3);
}

.profile__hero-stamp strong {
  font: 800 var(--fs-lg) var(--font-display);
}

.profile__hero-stamp span {
  font: 700 10px/1.2 var(--font-mono);
}

.profile-card {
  display: grid;
  grid-template-columns: auto 1fr auto;
  align-items: center;
  gap: var(--sp-5);
  padding: var(--sp-5);
  background: var(--paper-3);
  border-top: var(--border);
  border-bottom: var(--border);
}

.profile-card__avatar {
  width: 92px;
  aspect-ratio: 1;
  display: grid;
  place-items: center;
  border: 3px solid var(--ink);
  border-radius: 50%;
  box-shadow: var(--shadow-hard-sm);
  font: 800 var(--fs-2xl) var(--font-display);
}

.profile-card__account {
  margin: 0 0 var(--sp-1);
  font: 700 var(--fs-xs) var(--font-mono);
  color: var(--ink-3);
}

.profile-card h2,
.chart-card h2,
.data-panel h2 {
  margin: 0;
  font-family: var(--font-display);
  font-size: var(--fs-lg);
}

.profile-card__bio {
  margin: var(--sp-2) 0;
  color: var(--ink-2);
}

.profile-card__meta {
  display: flex;
  flex-wrap: wrap;
  gap: var(--sp-2) var(--sp-5);
  font-size: var(--fs-sm);
  color: var(--ink-3);
}

.stat-grid {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: var(--sp-4);
}

.stat-card {
  min-height: 142px;
  display: flex;
  flex-direction: column;
  padding: var(--sp-4);
  overflow: hidden;
  background-image: repeating-linear-gradient(
    135deg,
    transparent 0 12px,
    rgba(27, 27, 27, 0.035) 12px 13px
  );
}

.stat-card--sun {
  background-color: var(--sun-soft);
}
.stat-card--mint {
  background-color: var(--mint-soft);
}
.stat-card--coral {
  background-color: var(--coral-soft);
}
.stat-card--sky {
  background-color: var(--sky-soft);
}

.stat-card > span {
  font-weight: 700;
  color: var(--ink-2);
}

.stat-card strong {
  margin: auto 0 0;
  font-size: var(--fs-2xl);
  line-height: 1;
}

.stat-card small {
  margin-top: var(--sp-2);
  color: var(--ink-3);
}

.chart-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--sp-5);
}

.chart-card {
  min-width: 0;
  min-height: 360px;
  padding: var(--sp-5);
  background: var(--paper-3);
  border-top: var(--border);
}

.chart-card__note {
  margin: var(--sp-3) 0 0;
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.chart-card__head {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: var(--sp-3);
  padding-bottom: var(--sp-4);
  border-bottom: 2px dashed rgba(27, 27, 27, 0.2);
}

.chart-card__head > span {
  flex: none;
  padding: var(--sp-1) var(--sp-2);
  border: 1px solid var(--ink);
  background: var(--paper-2);
  font-size: var(--fs-xs);
}

.chart-card__empty {
  margin: var(--sp-6) 0 0;
  text-align: center;
  color: var(--ink-3);
}

.status-chart__body {
  min-height: 260px;
  display: grid;
  grid-template-columns: minmax(160px, 0.9fr) minmax(190px, 1.1fr);
  align-items: center;
  gap: var(--sp-5);
  padding-top: var(--sp-4);
}

.donut {
  position: relative;
  width: min(100%, 220px);
  aspect-ratio: 1;
  margin: 0 auto;
}

.donut svg {
  width: 100%;
  height: 100%;
  transform: rotate(-90deg);
}

.donut circle {
  fill: none;
  stroke-width: 14;
}

.donut__track {
  stroke: var(--paper-2);
}
.donut__segment {
  transition: stroke-dasharray var(--dur-base) var(--ease);
}

.donut__center {
  position: absolute;
  inset: 0;
  display: grid;
  place-content: center;
  text-align: center;
}

.donut__center strong {
  font-size: var(--fs-2xl);
  line-height: 1;
}

.donut__center span {
  margin-top: var(--sp-1);
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.status-legend {
  display: grid;
  gap: var(--sp-2);
  margin: 0;
  padding: 0;
  list-style: none;
}

.status-legend li {
  display: grid;
  grid-template-columns: 12px 1fr auto 38px;
  align-items: center;
  gap: var(--sp-2);
  padding-bottom: var(--sp-2);
  border-bottom: 1px dashed rgba(27, 27, 27, 0.18);
}

.status-legend i {
  width: 12px;
  height: 12px;
  border: 1px solid var(--ink);
}

.status-legend small {
  text-align: right;
  color: var(--ink-3);
}

.score-bars {
  height: 250px;
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  align-items: end;
  gap: var(--sp-4);
  padding: var(--sp-5) var(--sp-2) 0;
  border-bottom: 2px solid var(--ink);
}

.score-bar {
  height: 100%;
  display: grid;
  grid-template-rows: 1fr auto;
  gap: var(--sp-2);
  text-align: center;
}

.score-bar__plot {
  min-height: 0;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  gap: var(--sp-2);
}

.score-bar__plot i {
  width: 100%;
  min-height: 0;
  display: block;
  border: 2px solid var(--ink);
  border-bottom: none;
  background: var(--coral);
  transition: height var(--dur-base) var(--ease);
}

.score-bar:nth-child(2) i {
  background: var(--sun);
}
.score-bar:nth-child(3) i {
  background: var(--sky);
}
.score-bar:nth-child(4) i {
  background: var(--mint);
}
.score-bar > span {
  font: 700 var(--fs-sm) var(--font-mono);
}

.tag-bars {
  display: grid;
  gap: var(--sp-4);
  padding-top: var(--sp-5);
}

.tag-bar__label {
  display: flex;
  justify-content: space-between;
  gap: var(--sp-3);
  margin-bottom: var(--sp-1);
  font-size: var(--fs-sm);
}

.tag-bar__track {
  height: 20px;
  border: 2px solid var(--ink);
  background: var(--paper-2);
}

.tag-bar__track i {
  height: 100%;
  display: block;
  background: var(--lilac);
  border-right: 2px solid var(--ink);
  transition: width var(--dur-base) var(--ease);
}

.tag-bar:nth-child(2n) .tag-bar__track i {
  background: var(--pink);
}
.tag-bar:nth-child(3n) .tag-bar__track i {
  background: var(--sky);
}

.heatmap {
  display: grid;
  grid-template-columns: repeat(12, minmax(0, 1fr));
  gap: var(--sp-2);
  padding-top: var(--sp-6);
}

.heatmap__month {
  min-width: 0;
  display: grid;
  gap: var(--sp-2);
  text-align: center;
}

.heatmap__cells {
  display: grid;
  gap: var(--sp-1);
}

.heatmap i,
.heatmap__legend i {
  aspect-ratio: 1;
  display: block;
  border: 1px solid var(--ink);
  background: var(--paper-2);
}

.heatmap__month > span {
  font-size: 10px;
  color: var(--ink-3);
  white-space: nowrap;
}

.heatmap .is-level-1,
.heatmap__legend .is-level-1 {
  background: var(--mint-soft);
}
.heatmap .is-level-2,
.heatmap__legend .is-level-2 {
  background: var(--mint);
}
.heatmap .is-level-3,
.heatmap__legend .is-level-3 {
  background: var(--sun);
}
.heatmap .is-level-4,
.heatmap__legend .is-level-4 {
  background: var(--coral);
}

.heatmap__legend {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: var(--sp-1);
  margin-top: var(--sp-5);
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.heatmap__legend i {
  width: 14px;
}

.data-panel {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: var(--sp-5);
  padding: var(--sp-5);
  border-top: 2px solid var(--danger);
  background: var(--paper-3);
}

.data-panel span {
  display: block;
  margin-top: var(--sp-2);
  color: var(--ink-3);
}

.profile-form {
  display: grid;
  gap: var(--sp-4);
}

.profile-form fieldset {
  margin: 0;
  padding: 0;
  border: 0;
}

.profile-form legend {
  margin-bottom: var(--sp-2);
  font-size: var(--fs-sm);
  font-weight: 700;
  color: var(--ink-2);
}

.avatar-options {
  display: flex;
  flex-wrap: wrap;
  gap: var(--sp-3);
}

.avatar-options label {
  position: relative;
  cursor: pointer;
}

.avatar-options input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.avatar-options span {
  width: 44px;
  aspect-ratio: 1;
  display: grid;
  place-items: center;
  border: 2px solid var(--ink);
  border-radius: 50%;
  font: 800 var(--fs-md) var(--font-display);
}

.avatar-options input:checked + span {
  outline: 3px solid var(--coral);
  outline-offset: 3px;
}

.avatar-options input:focus-visible + span {
  outline: 3px solid var(--coral);
  outline-offset: 3px;
}

@media (max-width: 1023px) {
  .stat-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
  .status-chart__body {
    grid-template-columns: 1fr;
  }
  .chart-card {
    min-height: auto;
  }
}

@media (max-width: 767px) {
  .profile {
    gap: var(--sp-5);
  }
  .profile__hero {
    align-items: center;
  }
  .profile__title {
    font-size: var(--fs-xl);
  }
  .profile__hero-stamp {
    width: 84px;
  }
  .profile-card {
    grid-template-columns: auto 1fr;
    gap: var(--sp-4);
  }
  .profile-card__avatar {
    width: 68px;
  }
  .profile-card > :deep(.btn) {
    grid-column: 1 / -1;
    width: 100%;
  }
  .chart-grid {
    grid-template-columns: 1fr;
  }
  .heatmap {
    gap: 3px;
  }
  .data-panel {
    align-items: stretch;
    flex-direction: column;
  }
}

@media (max-width: 520px) {
  .profile__hero-stamp {
    display: none;
  }
  .stat-grid {
    grid-template-columns: 1fr;
  }
  .stat-card {
    min-height: 118px;
  }
  .chart-card {
    padding: var(--sp-4);
  }
  .chart-card__head {
    flex-direction: column;
  }
  .score-bars {
    gap: var(--sp-2);
  }
  .status-chart__body {
    gap: var(--sp-3);
  }
}
</style>
