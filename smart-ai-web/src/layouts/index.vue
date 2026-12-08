<template>
  <div class="app-shell">
    <ambient-backdrop variant="workspace" />

    <a-layout class="app-layout">
      <a-layout-header class="header">
        <div class="brand">
          <span class="brand-mark">S</span>
          <span class="brand-copy">
            <strong>SmartAI</strong>
            <small>AI WORKSPACE</small>
          </span>
        </div>
        <a-menu
          v-model:selected-keys="current"
          mode="horizontal"
          theme="dark"
          :items="items"
          class="menu"
          @click="switchPage"
        />
        <div v-if="userInfo" class="user-info">
          <span class="user-welcome">
            欢迎,
            <strong>{{ userInfo.username }}</strong>
          </span>
          <a-button class="logout-button" type="default" @click="handleLogout">退出登录</a-button>
        </div>
      </a-layout-header>
      <a-layout-content class="app-content">
        <router-view v-slot="{ Component }">
          <transition name="page-shift" mode="out-in">
            <component :is="Component" />
          </transition>
        </router-view>
      </a-layout-content>
    </a-layout>
  </div>
</template>

<script setup>
import { h, ref, computed } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { useUserStore } from '@/stores/user'
import { AliwangwangOutlined, EditOutlined } from '@ant-design/icons-vue'
import AmbientBackdrop from '@/components/AmbientBackdrop.vue'

const userStore = useUserStore()
const current = ref([useRoute().name])
const items = ref([
  {
    key: 'chat',
    icon: () => h(AliwangwangOutlined),
    label: 'AI Chat',
    title: 'AI Chat'
  },
  {
    key: 'drawing',
    icon: () => h(EditOutlined),
    label: 'AI 绘画',
    title: 'AI 绘画'
  }
])
const router = useRouter()

const userInfo = computed(() => userStore.getUserInfo)

function switchPage(item) {
  router.push({ path: item.key })
}

function handleLogout() {
  // 清除store中的用户信息
  userStore.clearUserInfo()

  // 跳转到登录页
  router.push('/login')
}
</script>

<style scoped lang="stylus">
.app-shell
  --workspace-header 68px
  position relative
  width 100%
  height 100dvh
  overflow hidden
  background var(--sa-bg)
  isolation isolate

.app-layout
  position relative
  z-index 1
  min-height 100dvh
  background transparent !important

.header
  position relative
  z-index 3
  height var(--workspace-header)
  display flex
  align-items center
  justify-content space-between
  padding 0 clamp(16px, 2.6vw, 38px)
  color var(--sa-text)
  background rgba(22, 35, 29, 0.76)
  border-bottom 1px solid var(--sa-border)
  box-shadow 0 12px 36px rgba(2, 9, 6, 0.16)
  backdrop-filter blur(22px) saturate(1.18)

  &::after
    content ""
    position absolute
    left 28px
    right 28px
    bottom -1px
    height 1px
    background linear-gradient(90deg, transparent, rgba(126, 248, 199, 0.28), transparent)

  .brand
    display flex
    align-items center
    gap 10px
    flex 0 0 auto
    min-width 168px

    .brand-mark
      display inline-flex
      align-items center
      justify-content center
      width 34px
      height 34px
      color var(--sa-accent)
      font-family "Cascadia Code", Consolas, monospace
      font-size 15px
      font-weight 600
      background rgba(103, 235, 179, 0.045)
      border 1px solid rgba(122, 242, 192, 0.28)
      border-radius 9px
      box-shadow 0 0 20px rgba(70, 229, 164, 0.06) inset

    .brand-copy
      display flex
      flex-direction column
      gap 1px

      strong
        color #f2faf6
        font-size 15px
        font-weight 600
        line-height 1.1
        letter-spacing -0.02em

      small
        color rgba(167, 202, 186, 0.56)
        font-family "Cascadia Code", Consolas, monospace
        font-size 7px
        letter-spacing 0.16em

  .menu
    flex 1
    justify-content center
    height var(--workspace-header)
    min-width 0
    margin 0 clamp(14px, 3vw, 42px)
    line-height var(--workspace-header)
    background transparent !important
    border none !important

    :deep(.ant-menu-item)
      height 38px
      margin-top 15px
      line-height 38px
      border-radius 9px

    :deep(.ant-menu-title-content)
      font-size 13px

  .user-info
    display flex
    align-items center
    gap 12px
    flex 0 0 auto

    .user-welcome
      color var(--sa-text-muted)
      font-size 12px

      strong
        color var(--sa-text-secondary)
        font-weight 500

    .logout-button
      color var(--sa-text-secondary)
      background rgba(40, 61, 51, 0.7)
      border-color var(--sa-border)

      &:hover,
      &:focus
        color var(--sa-accent-strong)
        background rgba(48, 73, 60, 0.86)
        border-color var(--sa-border-strong)

.app-content
  position relative
  height calc(100dvh - var(--workspace-header))
  min-height 0
  overflow hidden
  background transparent

@media (max-width: 760px)
  .app-shell
    --workspace-header 62px

  .header
    padding 0 12px

    .brand
      min-width auto

      .brand-copy small
        display none

    .menu
      margin 0 8px

      :deep(.ant-menu-item)
        margin-top 12px
        padding 0 9px

    .user-info
      gap 8px

      .user-welcome
        display none

      .logout-button
        padding 0 11px
        font-size 12px

@media (max-width: 520px)
  .brand-copy
    display none

  .menu
    :deep(.ant-menu-item-icon)
      margin-inline-end 4px !important

  .menu
    :deep(.ant-menu-title-content)
      font-size 12px
</style>
