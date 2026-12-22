<!--
  帖子详情视图（D 负责）
  职责：/forum/:id 可直达可刷新；展示完整正文（保留换行）、关联番剧卡、点赞防重切换与按时间正序的评论区。
  边界：id 不存在时展示友好 EmptyState，不白屏。
-->
<script setup>
import { computed, ref, watch } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import * as db from '../../data/db.js'
import { useToast } from '../../composables/useToast.js'
import { formatDateTime, fromNow, initialOf } from '../../utils/format.js'
import BaseButton from '../../components/ui/BaseButton.vue'
import BasePanel from '../../components/ui/BasePanel.vue'
import BaseTag from '../../components/ui/BaseTag.vue'
import EmptyState from '../../components/ui/EmptyState.vue'
import CommentList from '../../components/forum/CommentList.vue'
import LikeButton from '../../components/forum/LikeButton.vue'

const route = useRoute()
const router = useRouter()
const toast = useToast()

const coverBroken = ref(false)

const postId = computed(() => String(route.params.id || ''))

watch(postId, () => {
  coverBroken.value = false
})

const userMap = computed(() => {
  void db.dbTick.value
  return Object.fromEntries(db.listUsers().map((user) => [user.id, user]))
})

const currentUser = computed(() => {
  void db.dbTick.value
  return db.getSession()
})

const post = computed(() => {
  void db.dbTick.value
  return postId.value ? db.getPost(postId.value) : null
})

const author = computed(() => (post.value ? userMap.value[post.value.authorId] || null : null))
const anime = computed(() =>
  post.value && post.value.animeId ? db.getAnime(post.value.animeId) : null,
)

const commentRows = computed(() => {
  void db.dbTick.value
  if (!post.value) return []
  return db.listComments(post.value.id).map((comment) => ({
    comment,
    author: userMap.value[comment.authorId] || null,
  }))
})

const likeCount = computed(() =>
  post.value && Array.isArray(post.value.likedBy) ? post.value.likedBy.length : 0,
)

const isLiked = computed(() => {
  const uid = currentUser.value?.id || ''
  if (!uid || !post.value || !Array.isArray(post.value.likedBy)) return false
  return post.value.likedBy.includes(uid)
})

// 热度公式（与列表页严格一致）：热度 = 点赞数 × 2 + 评论数 × 3
const heat = computed(() => likeCount.value * 2 + commentRows.value.length * 3)

const likedNamesText = computed(() => {
  if (!post.value || !Array.isArray(post.value.likedBy) || !post.value.likedBy.length) {
    return '还没有人点赞，点个赞支持一下楼主吧'
  }
  const names = post.value.likedBy.slice(0, 5).map((uid) => userMap.value[uid]?.nickname || '番友')
  const suffix =
    post.value.likedBy.length > 5 ? ` 等 ${post.value.likedBy.length} 人觉得很赞` : ' 觉得很赞'
  return `${names.join('、')}${suffix}`
})

const authorName = computed(() => author.value?.nickname || '匿名番友')
const authorAvatarBg = computed(() => author.value?.avatarSeed || 'var(--sun)')
const authorInitial = computed(() => initialOf(authorName.value))

function backToList(board = '') {
  const query = board ? { board } : {}
  router.push({ name: 'forum', query })
}

function goCreateInSameBoard() {
  const query = post.value?.board ? { board: post.value.board } : {}
  router.push({ name: 'forum-new', query })
}

function goAnimeInLibrary() {
  if (!anime.value) return
  router.push({ path: '/library', query: { q: anime.value.title } })
}

function goWriteJournal() {
  if (!anime.value) return
  // 跨页协作原则：只通过 URL query 传递 animeId，零模块耦合
  router.push({ path: '/journal/new', query: { animeId: anime.value.id } })
}

function onToggleLike() {
  if (!post.value) return
  const result = db.toggleLike(post.value.id)
  if (!result) {
    toast.error('请先登录后再点赞')
    return
  }
  toast.info(result.liked ? '已赞同这篇帖子 ♥' : '已取消点赞')
}

function onAddComment(content) {
  if (!post.value) return
  try {
    db.addComment({
      postId: post.value.id,
      content,
    })
    toast.success('评论已发布')
  } catch (err) {
    toast.error(err?.message || '评论发送失败，请稍后重试')
  }
}
</script>

<template>
  <div class="container page detail-page">
    <div class="detail-page__inner">
      <!-- 顶部导航条 -->
      <div class="detail-page__topbar">
        <BaseButton variant="soft" size="sm" @click="backToList()">← 返回论坛列表</BaseButton>
        <BaseButton v-if="post" variant="solid" size="sm" @click="goCreateInSameBoard">
          ＋ 发新帖
        </BaseButton>
      </div>

      <!-- 异常/不存在 id 兜底 -->
      <EmptyState
        v-if="!post"
        icon="✉"
        title="找不到这篇帖子"
        description="它可能不存在，或者链接里的帖子地址写错了。"
        action-label="返回论坛列表"
        @action="backToList()"
      />

      <!-- 帖子正文与评论区 -->
      <template v-else>
        <BasePanel class="post-sheet">
          <!-- 顶部标签与热度行 -->
          <div class="post-sheet__meta">
            <button
              type="button"
              class="post-sheet__board"
              :aria-label="`查看 ${post.board} 板块全部帖子`"
              @click="backToList(post.board)"
            >
              # {{ post.board }}
            </button>

            <span
              class="post-sheet__heat"
              :title="`热度 = 点赞(${likeCount})×2 + 评论(${commentRows.length})×3`"
            >
              🔥 热度 <strong class="mono">{{ heat }}</strong>
            </span>

            <time class="post-sheet__date" :datetime="new Date(post.createdAt).toISOString()">
              {{ formatDateTime(post.createdAt) }}（{{ fromNow(post.createdAt) }}）
            </time>
          </div>

          <!-- 标题 -->
          <h1 class="post-sheet__title">{{ post.title }}</h1>

          <!-- 作者信息栏 -->
          <div class="post-sheet__author">
            <span
              class="post-sheet__avatar"
              :style="{ background: authorAvatarBg }"
              aria-hidden="true"
            >
              {{ authorInitial }}
            </span>
            <div class="post-sheet__author-info">
              <div class="post-sheet__author-line">
                <strong>{{ authorName }}</strong>
                <span v-if="author?.username" class="muted small">@{{ author.username }}</span>
                <span class="post-sheet__op-tag">楼主</span>
              </div>
              <p v-if="author?.bio" class="post-sheet__bio">{{ author.bio }}</p>
            </div>
          </div>

          <!-- 关联番剧卡片（可选） -->
          <aside v-if="anime" class="related-anime" aria-label="帖子关联番剧">
            <div class="related-anime__cover">
              <img
                v-if="anime.cover?.src && !coverBroken"
                :src="anime.cover.src"
                :alt="`${anime.title} 海报`"
                @error="coverBroken = true"
              />
              <span v-else class="related-anime__fallback">{{ initialOf(anime.title) }}</span>
            </div>

            <div class="related-anime__body">
              <p class="related-anime__eyebrow">关联番剧</p>
              <strong class="related-anime__title">{{ anime.title }}</strong>
              <p class="related-anime__sub">
                {{ anime.titleJp }} · {{ anime.year }} · {{ anime.type }} · {{ anime.episodes }} 集
                ·
                {{ anime.studio }}
              </p>
              <div class="related-anime__tags">
                <BaseTag v-for="tag in anime.tags" :key="tag" :label="tag" tone="mint" size="sm" />
              </div>
            </div>

            <div class="related-anime__actions">
              <BaseButton variant="soft" size="sm" @click="goAnimeInLibrary">去番剧库看</BaseButton>
              <BaseButton variant="solid" size="sm" @click="goWriteJournal">写进手帐</BaseButton>
            </div>
          </aside>

          <!-- 完整正文：保留换行，长文安全折行 -->
          <div class="post-sheet__content">{{ post.content }}</div>

          <!-- 底部点赞互动栏 -->
          <footer class="post-sheet__foot">
            <LikeButton
              :liked="isLiked"
              :count="likeCount"
              size="md"
              show-label
              @toggle="onToggleLike"
            />
            <p class="post-sheet__likers">{{ likedNamesText }}</p>
          </footer>
        </BasePanel>

        <!-- 评论列表与即时发送区 -->
        <CommentList
          :items="commentRows"
          :post-author-id="post.authorId"
          :current-user="currentUser"
          @submit="onAddComment"
        />
      </template>
    </div>
  </div>
</template>

<style scoped>
.detail-page__inner {
  max-width: 900px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: var(--sp-5);
}

.detail-page__topbar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.post-sheet__meta {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.post-sheet__board {
  padding: 4px 12px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--mint-soft);
  font-size: var(--fs-xs);
  font-weight: 800;
  color: var(--ink);
}

.post-sheet__board:hover {
  background: var(--mint);
}

.post-sheet__heat {
  padding: 4px 11px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--sun-soft);
  font-size: var(--fs-xs);
  font-weight: 700;
}

.post-sheet__date {
  margin-left: auto;
  font-size: var(--fs-xs);
  color: var(--ink-3);
}

.post-sheet__title {
  margin-top: var(--sp-4);
  font-family: var(--font-display);
  font-size: var(--fs-xl);
  line-height: 1.35;
  overflow-wrap: anywhere;
}

.post-sheet__author {
  display: flex;
  align-items: center;
  gap: var(--sp-3);
  margin-top: var(--sp-4);
  padding: var(--sp-3);
  border: var(--border);
  border-radius: var(--r-sm);
  background: var(--paper-2);
}

.post-sheet__avatar {
  width: 44px;
  height: 44px;
  flex: none;
  display: grid;
  place-items: center;
  border: var(--border);
  border-radius: 50%;
  box-shadow: var(--shadow-hard-sm);
  font-family: var(--font-display);
  font-size: var(--fs-md);
  font-weight: 800;
  color: var(--ink);
}

.post-sheet__author-info {
  min-width: 0;
  flex: 1;
}

.post-sheet__author-line {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-2);
}

.post-sheet__op-tag {
  padding: 1px 8px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-pill);
  background: var(--sun);
  font-size: 11px;
  font-weight: 800;
}

.post-sheet__bio {
  margin-top: 2px;
  font-size: var(--fs-xs);
  color: var(--ink-2);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.related-anime {
  display: grid;
  grid-template-columns: 64px minmax(0, 1fr) auto;
  align-items: center;
  gap: var(--sp-3);
  margin-top: var(--sp-4);
  padding: var(--sp-3) var(--sp-4);
  border: var(--border);
  border-radius: var(--r-md);
  background: var(--mint-soft);
  box-shadow: var(--shadow-hard-sm);
}

.related-anime__cover {
  width: 64px;
  height: 88px;
  border: 1.5px solid var(--ink);
  border-radius: var(--r-xs);
  overflow: hidden;
  background: var(--cream);
  display: grid;
  place-items: center;
}

.related-anime__cover img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.related-anime__fallback {
  font-family: var(--font-display);
  font-size: var(--fs-lg);
  font-weight: 800;
}

.related-anime__body {
  display: flex;
  flex-direction: column;
  gap: 3px;
  min-width: 0;
}

.related-anime__eyebrow {
  font-family: var(--font-mono);
  font-size: 11px;
  font-weight: 700;
  color: var(--clay);
}

.related-anime__title {
  font-family: var(--font-display);
  font-size: var(--fs-md);
}

.related-anime__sub {
  font-size: var(--fs-xs);
  color: var(--ink-2);
}

.related-anime__tags {
  display: flex;
  flex-wrap: wrap;
  gap: 4px;
  margin-top: 2px;
}

.related-anime__actions {
  display: flex;
  flex-direction: column;
  gap: var(--sp-2);
}

.post-sheet__content {
  margin-top: var(--sp-5);
  padding: var(--sp-2) 0;
  font-size: var(--fs-base);
  line-height: 1.85;
  color: var(--ink);
  white-space: pre-wrap;
  overflow-wrap: anywhere;
}

.post-sheet__foot {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: var(--sp-3);
  margin-top: var(--sp-5);
  padding-top: var(--sp-4);
  border-top: var(--border-soft);
}

.post-sheet__likers {
  font-size: var(--fs-sm);
  color: var(--ink-2);
}

@media (max-width: 767px) {
  .post-sheet__date {
    width: 100%;
    margin-left: 0;
  }

  .post-sheet__title {
    font-size: var(--fs-lg);
  }

  .related-anime {
    grid-template-columns: 56px minmax(0, 1fr);
    padding: var(--sp-3);
  }

  .related-anime__cover {
    width: 56px;
    height: 78px;
  }

  .related-anime__actions {
    grid-column: 1 / -1;
    flex-direction: row;
  }

  .related-anime__actions :deep(.btn) {
    flex: 1;
  }
}
</style>
