<template>
  <div class="err-container">
    <ambient-backdrop variant="error" />

    <div class="err-wrapper">
      <div class="err-left">
        <img class="err-pic" :src="pic404" loading="lazy" alt="404" />
        <img class="pic-404-child left" :src="pic404Cloud" alt="404" loading="lazy" />
        <img class="pic-404-child mid" :src="pic404Cloud" alt="404" loading="lazy" />
        <img class="pic-404-child right" :src="pic404Cloud" alt="404" loading="lazy" />
      </div>
      <div class="err-right">
        <div class="err-code">ERROR / 404</div>
        <div class="err-page">Page Not Found</div>
        <div class="err-not-found">您访问的页面可能被删除或者不存在了</div>
        <div class="err-index">
          <a-button class="back-btn" type="primary" shape="round" @click="returnIndex">
            返回首页
          </a-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

import pic404 from '@/assets/img/404.png'
import pic404Cloud from '@/assets/img/404_cloud.png'
import AmbientBackdrop from '@/components/AmbientBackdrop.vue'

const router = useRouter()
const returnIndex = () => router.push('/')
</script>

<style lang="stylus" scoped>
.err-container
  position: relative
  width: 100%
  height: 100dvh
  min-height: 0
  display: flex
  justify-content: center
  align-items: center
  padding: clamp(18px, 4vw, 56px)
  overflow: hidden
  isolation: isolate
  background: var(--sa-bg)

.err-wrapper
  position: relative
  z-index: 1
  display: flex
  flex-direction: row
  align-items: center
  justify-content: center
  width: 100%
  max-width: 1080px
  min-height: calc(100dvh - 64px)
  padding: clamp(28px, 5vw, 64px)
  gap: clamp(24px, 5vw, 64px)
  flex-wrap: nowrap
  background: linear-gradient(145deg, rgba(39, 57, 50, 0.92), rgba(24, 38, 32, 0.94))
  border: 1px solid var(--sa-border)
  border-radius: 24px
  box-shadow: var(--sa-shadow)
  backdrop-filter: blur(24px) saturate(1.16)

  &::before
    content: ""
    position: absolute
    top: -1px
    left: 70px
    right: 70px
    height: 1px
    background: linear-gradient(90deg, transparent, rgba(126, 248, 199, 0.62), transparent)

.err-left, .err-right
  flex: 1 1 0
  min-width: 0

.err-left
  position: relative
  display: flex
  justify-content: center
  img.err-pic
    width: clamp(220px, 36vw, 470px)
    filter: grayscale(1) sepia(0.32) hue-rotate(84deg) brightness(1.12) drop-shadow(0 20px 38px rgba(0, 0, 0, 0.22))
  .pic-404-child
    position: absolute
    will-change: transform, opacity
    opacity: 0.76
    filter: grayscale(1) sepia(0.3) hue-rotate(84deg) brightness(1.16)
  .left
    width: clamp(50px, 8vw, 80px)
    top: -60px
    left: 25%
    transform: translate(32%,10%)
    opacity: 0
    animation-name: cloudLeft
    animation-duration: 2s
    animation-timing-function: linear
    animation-fill-mode: forwards
    animation-delay: 1s
  .mid
    width: clamp(30px, 5vw, 46px)
    top: -60px
    left: 45%
    transform: translate(52%,10%)
    opacity: 0
    animation-name: cloudMid
    animation-duration: 2s
    animation-timing-function: linear
    animation-fill-mode: forwards
    animation-delay: 1.2s
  .right
    width: clamp(40px, 6vw, 62px)
    top: -60px
    left: 55%
    transform: translate(60%,40%)
    opacity: 0
    animation-name: cloudRight
    animation-duration: 2s
    animation-timing-function: linear
    animation-fill-mode: forwards
    animation-delay: 1s

.err-right
  display: flex
  flex-direction: column
  justify-content: center
  gap: 18px
  .err-code
    color: rgba(132, 241, 194, 0.72)
    font-family: "Cascadia Code", Consolas, monospace
    font-size: 10px
    font-weight: 500
    letter-spacing: 0.18em
    opacity: 0
    animation-name: slideUp
    animation-duration: 0.8s
    animation-fill-mode: forwards
  .err-page
    font-size: clamp(24px, 4vw, 40px)
    font-weight: 600
    color: #f3faf7
    letter-spacing: -0.04em
    opacity: 0
    animation-name: slideUp
    animation-duration: 1s
    animation-delay: 0.08s
    animation-fill-mode: forwards
  .err-not-found
    font-size: clamp(14px, 2vw, 20px)
    font-weight: 400
    color: var(--sa-text-secondary)
    line-height: 1.65
    opacity: 0
    animation-name: slideUp
    animation-duration: 1s
    animation-delay: 0.16s
    animation-fill-mode: forwards
  .err-index
    opacity: 0
    animation-name: slideUp
    animation-duration: 1s
    animation-delay: 0.24s
    animation-fill-mode: forwards
    .back-btn
      width: clamp(110px, 17vw, 142px)
      height: 42px
      font-size: 13px
      box-shadow: 0 0 28px rgba(102, 240, 182, 0.14)

@keyframes cloudLeft
  0%   { transform: translate(32%,10%); opacity:0; }
  20%  { transform: translate(20%,25%); opacity:1; }
  80%  { transform: translate(-20%,65%); opacity:1; }
  100% { transform: translate(-30%,80%); opacity:0; }

@keyframes cloudMid
  0%   { transform: translate(52%,10%); opacity:0; }
  20%  { transform: translate(46%,40%); opacity:1; }
  70%  { transform: translate(28%,130%); opacity:1; }
  100% { transform: translate(22%,160%); opacity:0; }

@keyframes cloudRight
  0%   { transform: translate(60%,40%); opacity:0; }
  20%  { transform: translate(56%,48%); opacity:1; }
  80%  { transform: translate(44%,80%); opacity:1; }
  100% { transform: translate(40%,100%); opacity:0; }

@keyframes slideUp
  0% { transform: translateY(80px); opacity:0; }
  100% { transform: translateY(0); opacity:1; }

@media (max-width: 760px)
  .err-container
    padding: 12px

  .err-wrapper
    flex-direction: column
    gap: 12px
    min-height: calc(100dvh - 24px)
    padding: 28px 24px
    text-align: center

  .err-left
    flex: 0 0 auto

    img.err-pic
      width: clamp(220px, 68vw, 300px)

  .err-right
    flex: 0 0 auto
    align-items: center

    .err-index
      margin-top: 4px
</style>
