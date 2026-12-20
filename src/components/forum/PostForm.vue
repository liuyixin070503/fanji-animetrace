<!--
  发帖表单（D 负责）
  校验统一走 useForm：板块必选、标题 5–40 字、正文 10–500 字、可选关联番剧；越界错误精准定位字段并自动聚焦。
-->
<script setup>
import { computed, nextTick, ref, watch } from 'vue'
import { BOARDS, isBoard } from '../../types/db.js'
import { custom, useForm } from '../../composables/useForm.js'
import { initialOf } from '../../utils/format.js'
import BaseButton from '../ui/BaseButton.vue'
import BaseInput from '../ui/BaseInput.vue'
import BaseSelect from '../ui/BaseSelect.vue'
import BaseTag from '../ui/BaseTag.vue'
import BaseTextarea from '../ui/BaseTextarea.vue'

const props = defineProps({
  initialBoard: { type: String, default: '' },
  initialAnimeId: { type: String, default: '' },
  animes: { type: Array, default: () => [] },
  submitting: { type: Boolean, default: false },
})

const emit = defineEmits(['submit', 'cancel'])

const previewCoverBroken = ref(false)

const BOARD_DESC = {
  讨论: '剧情考据、角色分析、观后长评',
  求推荐: '书荒番荒、按口味找下一部',
  吐槽: '节奏槽点、意难平、轻松碎碎念',
  '资源/情报': '放送消息、设定集、周边与音乐情报',
}

function validateTitle(value) {
  const len = String(value ?? '').trim().length
  if (len === 0) return '请填写帖子标题（5–40 个字）'
  if (len < 5) return `标题至少需要 5 个字（当前 ${len} 字）`
  if (len > 40) return `标题最多不能超过 40 个字（当前 ${len} 字）`
  return null
}

function validateContent(value) {
  const len = String(value ?? '').trim().length
  if (len === 0) return '请填写帖子正文（10–500 个字）'
  if (len < 10) return `正文至少需要 10 个字（当前 ${len} 字）`
  if (len > 500) return `正文最多不能超过 500 个字（当前 ${len} 字）`
  return null
}

const form = useForm(
  {
    board: isBoard(props.initialBoard) ? props.initialBoard : BOARDS[0],
    animeId: props.initialAnimeId || '',
    title: '',
    content: '',
  },
  {
    board: [custom((val) => isBoard(val), '请选择一个发帖板块')],
    title: [(val) => validateTitle(val)],
    content: [(val) => validateContent(val)],
  },
)

const animeOptions = computed(() =>
  props.animes.map((item) => ({
    value: item.id,
    label: `${item.title}（${item.year} · ${item.studio}）`,
  })),
)

const selectedAnime = computed(
  () => props.animes.find((item) => item.id === form.values.animeId) || null,
)

watch(
  () => props.initialBoard,
  (next) => {
    if (isBoard(next)) form.values.board = next
  },
)

watch(
  () => props.initialAnimeId,
  (next) => {
    form.values.animeId = next || ''
  },
)

watch(
  () => form.values.animeId,
  () => {
    previewCoverBroken.value = false
  },
)

// 输入过程中若字段已触碰过，实时重验以立即消除或更新红字提示
watch(
  () => form.values.title,
  () => {
    if (form.touched.title) form.validateField('title')
  },
)

watch(
  () => form.values.content,
  () => {
    if (form.touched.content) form.validateField('content')
  },
)

const titleCount = computed(() => String(form.values.title ?? '').trim().length)
const contentCount = computed(() => String(form.values.content ?? '').trim().length)

const titleOut = computed(
  () => titleCount.value > 40 || (form.touched.title && titleCount.value < 5),
)
const contentOut = computed(
  () => contentCount.value > 500 || (form.touched.content && contentCount.value < 10),
)

async function focusFirstInvalidField() {
  await nextTick()
  const fieldOrder = [
    { key: 'title', id: 'post-title' },
    { key: 'content', id: 'post-content' },
  ]
  for (const item of fieldOrder) {
    if (form.errors[item.key]) {
      const el = document.getElementById(item.id)
      if (el) {
        el.scrollIntoView({ behavior: 'smooth', block: 'center' })
        el.focus()
      }
      break
    }
  }
}

async function onSubmit() {
  const { ok } = await form.handleSubmit((values) => {
    emit('submit', {
      board: values.board,
      animeId: values.animeId || null,
      title: values.title.trim(),
      content: values.content.trim(),
    })
  })
  if (!ok) {
    await focusFirstInvalidField()
  }
}

function selectBoard(board) {
  form.values.board = board
  form.validateField('board')
}
</script>

<template>
  <form class="post-form" novalidate @submit.prevent="onSubmit">
    <!-- 1. 板块单选 -->
    <fieldset class="post-form__group">
      <legend class="post-form__legend">
        选择板块
        <span class="post-form__req" aria-hidden="true">*</span>
      </legend>
      <div class="board-picker" role="radiogroup" aria-label="发帖板块">
        <button
          v-for="board in BOARDS"
          :key="board"
          type="button"
          role="radio"
          class="board-option"
          :class="{ 'is-selected': form.values.board === board }"
          :aria-checked="form.values.board === board"
          @click="selectBoard(board)"
        >
          <span class="board-option__name"># {{ board }}</span>
          <span class="board-option__desc">{{ BOARD_DESC[board] }}</span>
        </button>
      </div>
      <p v-if="form.errors.board" class="post-form__error" role="alert">{{ form.errors.board }}</p>
    </fieldset>

    <!-- 2. 帖子标题（5-40 字） -->
    <div class="post-form__field">
      <div class="post-form__label-row">
        <label class="post-form__label" for="post-title">
          帖子标题
          <span class="post-form__req" aria-hidden="true">*</span>
        </label>
        <span class="post-form__counter" :class="{ 'is-invalid': titleOut }">
          有效字数 {{ titleCount }} / 40（需 5–40 字）
        </span>
      </div>
      <BaseInput
        id="post-title"
        v-model="form.values.title"
        placeholder="一句话概括你想聊的话题（5–40 字）"
        required
        :disabled="submitting || form.submitting.value"
        :error="form.touched.title ? form.errors.title : ''"
        hint="清晰具体的标题更容易吸引同好回复"
        @blur="form.blur('title')"
      />
    </div>

    <!-- 3. 关联番剧（可选） -->
    <div class="post-form__field">
      <BaseSelect
        id="post-anime"
        v-model="form.values.animeId"
        label="关联番剧（可选）"
        placeholder="不关联特定番剧（综合话题）"
        :options="animeOptions"
        :disabled="submitting || form.submitting.value"
        hint="关联后帖子卡片与详情页会展示该番剧快捷入口"
      />

      <div v-if="selectedAnime" class="anime-preview">
        <div class="anime-preview__cover">
          <img
            v-if="selectedAnime.cover?.src && !previewCoverBroken"
            :src="selectedAnime.cover.src"
            :alt="`${selectedAnime.title} 海报`"
            @error="previewCoverBroken = true"
          />
          <span v-else class="anime-preview__fallback">{{ initialOf(selectedAnime.title) }}</span>
        </div>
        <div class="anime-preview__meta">
          <strong class="anime-preview__title">{{ selectedAnime.title }}</strong>
          <p class="anime-preview__sub">
            {{ selectedAnime.titleJp }} · {{ selectedAnime.year }} · {{ selectedAnime.studio }}
          </p>
          <div class="anime-preview__tags">
            <BaseTag
              v-for="tag in selectedAnime.tags"
              :key="tag"
              :label="tag"
              tone="mint"
              size="sm"
            />
          </div>
        </div>
        <BaseButton
          variant="soft"
          size="sm"
          aria-label="取消关联这部番剧"
          @click="form.values.animeId = ''"
        >
          取消关联
        </BaseButton>
      </div>
    </div>

    <!-- 4. 帖子正文（10-500 字） -->
    <div class="post-form__field">
      <div class="post-form__label-row">
        <label class="post-form__label" for="post-content">
          帖子正文
          <span class="post-form__req" aria-hidden="true">*</span>
        </label>
        <span class="post-form__counter" :class="{ 'is-invalid': contentOut }">
          有效字数 {{ contentCount }} / 500（需 10–500 字）
        </span>
      </div>
      <BaseTextarea
        id="post-content"
        v-model="form.values.content"
        :rows="7"
        :maxlength="520"
        :show-count="false"
        placeholder="写下你的观后感想、求番条件、考据细节或吐槽（10–500 字，保留段落换行）……"
        required
        :disabled="submitting || form.submitting.value"
        :error="form.touched.content ? form.errors.content : ''"
        hint="支持多段换行展示，建议分点或分段书写提升阅读体验"
        @blur="form.blur('content')"
      />
    </div>

    <!-- 5. 操作区 -->
    <div class="post-form__actions">
      <BaseButton
        variant="soft"
        size="md"
        :disabled="submitting || form.submitting.value"
        @click="emit('cancel')"
      >
        取消返回
      </BaseButton>
      <BaseButton
        type="submit"
        variant="coral"
        size="lg"
        :loading="submitting || form.submitting.value"
      >
        {{ submitting || form.submitting.value ? '发布中…' : '发布帖子 →' }}
      </BaseButton>
    </div>
  </form>
</template>

<style scoped>
.post-form {
  display: flex;
  flex-direction: column;
  gap: var(--sp-5);
}

.post-form__group {
  margin: 0;
  padding: 0;
  border: none;
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.post-form__legend,
.post-form__label {
  font-size: var(--fs-sm);
  font-weight: 800;
  color: var(--ink-2);
}

.post-form__req {
  color: var(--danger);
  margin-left: 2px;
}

.post-form__field {
  display: flex;
  flex-direction: column;
  gap: 6px;
}

.post-form__label-row {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.post-form__counter {
  font-family: var(--font-mono);
  font-size: var(--fs-xs);
  color: var(--ink-3);
  font-variant-numeric: tabular-nums;
}

.post-form__counter.is-invalid {
  color: var(--danger);
  font-weight: 700;
}

.board-picker {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: var(--sp-3);
}

.board-option {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  gap: 4px;
  padding: var(--sp-3) var(--sp-4);
  border: var(--border);
  border-radius: var(--r-sm);
  background: var(--paper-3);
  box-shadow: var(--shadow-hard-sm);
  text-align: left;
  transition:
    transform var(--dur-fast) var(--ease),
    box-shadow var(--dur-fast) var(--ease),
    background-color var(--dur-fast) var(--ease);
}

.board-option:hover {
  transform: translate(-1px, -1px);
  box-shadow: 3px 3px 0 var(--ink);
  background: var(--paper-2);
}

.board-option.is-selected {
  background: var(--sun);
  box-shadow: var(--shadow-hard-sm);
}

.board-option__name {
  font-size: var(--fs-base);
  font-weight: 800;
  color: var(--ink);
}

.board-option__desc {
  font-size: var(--fs-xs);
  color: var(--ink-2);
}

.anime-preview {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  margin-top: var(--sp-2);
  padding: var(--sp-3);
  border: var(--border);
  border-radius: var(--r-sm);
  background: var(--mint-soft);
  box-shadow: var(--shadow-hard-sm);
}

.anime-preview__cover {
  width: 48px;
  height: 66px;
  flex: none;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-xs);
  overflow: hidden;
  background: var(--cream);
  display: grid;
  place-items: center;
}

.anime-preview__cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.anime-preview__fallback {
  font-family: var(--font-display);
  font-weight: 800;
  font-size: var(--fs-md);
}

.anime-preview__meta {
  flex: 1;
  min-width: 0;
  display: flex;
  flex-direction: column;
  gap: 4px;
}

.anime-preview__title {
  font-size: var(--fs-base);
  font-weight: 800;
}

.anime-preview__sub {
  font-size: var(--fs-xs);
  color: var(--ink-2);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.anime-preview__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
}

.post-form__error {
  font-size: var(--fs-xs);
  font-weight: 700;
  color: var(--danger);
}

.post-form__actions {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  flex-wrap: wrap;
  gap: var(--sp-3);
  padding-top: var(--sp-3);
  border-top: var(--border-soft);
}

@media (max-width: 640px) {
  .board-picker {
    grid-template-columns: 1fr;
  }

  .anime-preview {
    flex-wrap: wrap;
  }

  .post-form__actions {
    flex-direction: column-reverse;
    align-items: stretch;
  }

  .post-form__actions :deep(.btn) {
    width: 100%;
  }
}

@media (prefers-reduced-motion: reduce) {
  .board-option:hover {
    transform: none;
  }
}
</style>
