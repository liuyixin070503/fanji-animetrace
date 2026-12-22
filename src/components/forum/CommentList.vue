<!--
  评论列表与发表框（D 负责）
  评论按时间正序渲染；空评论/超长评论走 useForm 拦截并定位输入框；发送后即时追加并清空。
-->
<script setup>
import { computed, nextTick, watch } from 'vue'
import { useForm } from '../../composables/useForm.js'
import { initialOf } from '../../utils/format.js'
import BaseButton from '../ui/BaseButton.vue'
import BaseTextarea from '../ui/BaseTextarea.vue'
import CommentItem from './CommentItem.vue'

const props = defineProps({
  /** [{ comment: Comment, author: User | null }] */
  items: { type: Array, default: () => [] },
  postAuthorId: { type: String, default: '' },
  currentUser: { type: Object, default: null },
})

const emit = defineEmits(['submit'])

function validateComment(value) {
  const trimmed = String(value ?? '').trim()
  if (!trimmed) return '评论内容不能为空，写两句再发送吧'
  if (trimmed.length > 200) return `评论最多 200 个字（当前 ${trimmed.length} 字）`
  return null
}

const form = useForm(
  { content: '' },
  {
    content: [(val) => validateComment(val)],
  },
)

watch(
  () => form.values.content,
  () => {
    if (form.touched.content) form.validateField('content')
  },
)

const myName = computed(() => props.currentUser?.nickname || '我')
const myAvatarBg = computed(() => props.currentUser?.avatarSeed || 'var(--sun)')
const myInitial = computed(() => initialOf(myName.value))

async function onSend() {
  const { ok } = await form.handleSubmit(async (values) => {
    emit('submit', values.content.trim())
    await nextTick()
    form.reset({ content: '' })
  })
  if (!ok) {
    await nextTick()
    const el = document.getElementById('comment-input')
    if (el) el.focus()
  }
}
</script>

<template>
  <section class="comments" aria-labelledby="comments-heading">
    <header class="comments__head">
      <div class="comments__title-wrap">
        <h2 id="comments-heading" class="comments__title">全部评论</h2>
        <span class="comments__badge mono">{{ items.length }}</span>
      </div>
      <span class="comments__hint">按时间正序排列</span>
    </header>

    <div v-if="!items.length" class="comments__empty" role="status">
      <p class="comments__empty-title">还没有人回复这篇帖子</p>
      <p class="comments__empty-sub">在下方写下第一条评论，抢下 #1 沙发吧。</p>
    </div>

    <ol v-else class="comments__list">
      <CommentItem
        v-for="(row, index) in items"
        :key="row.comment.id"
        :comment="row.comment"
        :author="row.author"
        :floor="index + 1"
        :is-op="row.comment.authorId === postAuthorId"
      />
    </ol>

    <form class="composer paper" novalidate @submit.prevent="onSend">
      <div class="composer__who">
        <span class="composer__avatar" :style="{ background: myAvatarBg }" aria-hidden="true">
          {{ myInitial }}
        </span>
        <span class="composer__label"
          >以 <strong>{{ myName }}</strong> 的身份参与讨论</span
        >
      </div>

      <BaseTextarea
        id="comment-input"
        v-model="form.values.content"
        label="发表评论"
        :rows="3"
        :maxlength="200"
        placeholder="写下你的想法、补充或推荐（1–200 字）……"
        required
        :error="form.touched.content ? form.errors.content : ''"
        @blur="form.blur('content')"
      />

      <div class="composer__foot">
        <span class="composer__tip">友善交流，理性讨论剧情与设定</span>
        <BaseButton type="submit" variant="coral" size="md" :loading="form.submitting.value">
          发送评论
        </BaseButton>
      </div>
    </form>
  </section>
</template>

<style scoped>
.comments {
  display: flex;
  flex-direction: column;
  gap: var(--sp-4);
}

.comments__head {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.comments__title-wrap {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
}

.comments__title {
  font-family: var(--font-display);
  font-size: var(--fs-lg);
}

.comments__badge {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  min-width: 26px;
  height: 24px;
  padding: 0 8px;
  border: var(--border);
  border-radius: var(--r-pill);
  background: var(--sun);
  font-size: var(--fs-xs);
  font-weight: 800;
}

.comments__hint {
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.comments__empty {
  padding: var(--sp-6) var(--sp-4);
  border: 2px dashed var(--ink-3);
  border-radius: var(--r-md);
  background: var(--paper-3);
  text-align: center;
}

.comments__empty-title {
  font-weight: 800;
  font-size: var(--fs-base);
}

.comments__empty-sub {
  margin-top: 4px;
  font-size: var(--fs-sm);
  color: var(--ink-3);
}

.comments__list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
}

.composer {
  display: flex;
  flex-direction: column;
  gap: var(--sp-3);
  padding: var(--sp-4) var(--sp-5);
  background: var(--paper-3);
}

.composer__who {
  display: flex;
  align-items: center;
  gap: var(--sp-2);
  font-size: var(--fs-sm);
  color: var(--ink-2);
}

.composer__avatar {
  width: 28px;
  height: 28px;
  flex: none;
  display: grid;
  place-items: center;
  border: 1.5px solid var(--ink);
  border-radius: 50%;
  font-family: var(--font-display);
  font-size: var(--fs-xs);
  font-weight: 800;
  color: var(--ink);
}

.composer__foot {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-3);
}

.composer__tip {
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

@media (max-width: 640px) {
  .composer {
    padding: var(--sp-4);
  }

  .composer__foot {
    flex-direction: column;
    align-items: stretch;
  }

  .composer__foot :deep(.btn) {
    width: 100%;
  }
}
</style>
