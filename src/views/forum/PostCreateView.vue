<!--
  发新帖视图（D 负责）
  职责：读取可选的 ?board= 与 ?animeId= 预填项 → 渲染 PostForm → 调 db.savePost 落盘并跳转到新帖详情页。
-->
<script setup>
import { computed, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import * as db from '../../data/db.js'
import { BOARDS, isBoard } from '../../types/db.js'
import { useToast } from '../../composables/useToast.js'
import BaseButton from '../../components/ui/BaseButton.vue'
import BasePanel from '../../components/ui/BasePanel.vue'
import PostForm from '../../components/forum/PostForm.vue'

const route = useRoute()
const router = useRouter()
const toast = useToast()

const animes = db.listAnime()
const submitting = ref(false)

const initialBoard = computed(() => {
  const raw = String(route.query.board || '')
  return isBoard(raw) ? raw : BOARDS[0]
})

const initialAnimeId = computed(() => {
  const raw = String(route.query.animeId || '')
  return animes.some((item) => item.id === raw) ? raw : ''
})

function goBack() {
  const query = isBoard(String(route.query.board || '')) ? { board: String(route.query.board) } : {}
  router.push({ name: 'forum', query })
}

function handlePublish(payload) {
  submitting.value = true
  try {
    const created = db.savePost({
      board: payload.board,
      animeId: payload.animeId || null,
      title: payload.title,
      content: payload.content,
    })
    toast.success('帖子已发布，正在打开详情页')
    router.push({ name: 'forum-detail', params: { id: created.id } })
  } catch (err) {
    toast.error(err?.message || '发帖失败，请确认登录状态后重试')
    submitting.value = false
  }
}
</script>

<template>
  <div class="container page create-page">
    <div class="create-page__inner">
      <div class="create-page__nav">
        <BaseButton variant="soft" size="sm" @click="goBack">← 返回论坛列表</BaseButton>
      </div>

      <header class="hero-band hero-band--mint create-page__hero">
        <p class="create-page__crumb">NEW TOPIC / 发一个新帖</p>
        <h1 class="title-card create-page__title">写下你想聊的话题</h1>
        <p class="create-page__lead">
          选好板块、写个 5–40 字的标题和 10–500 字的正文；如果聊的是具体某部番，还可以顺手关联上它。
        </p>
      </header>

      <BasePanel title="帖子内容" subtitle="带 * 的为必填项，提交前会自动检查字数范围">
        <PostForm
          :initial-board="initialBoard"
          :initial-anime-id="initialAnimeId"
          :animes="animes"
          :submitting="submitting"
          @submit="handlePublish"
          @cancel="goBack"
        />
      </BasePanel>
    </div>
  </div>
</template>

<style scoped>
.create-page__inner {
  max-width: 840px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: var(--sp-4);
}

.create-page__nav {
  display: flex;
  align-items: center;
}

.create-page__crumb {
  font-family: var(--font-mono);
  font-size: 11px;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--ink-2);
  margin-bottom: var(--sp-3);
}

.create-page__title {
  font-family: var(--font-display);
}

.create-page__lead {
  margin-top: var(--sp-3);
  max-width: 54ch;
  padding: var(--sp-2) var(--sp-3);
  border: var(--border);
  background: var(--paper-3);
  font-size: var(--fs-sm);
  line-height: 1.7;
}
</style>
