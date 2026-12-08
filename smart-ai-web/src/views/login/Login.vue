<template>
  <div class="login-page">
    <canvas ref="signalCanvasRef" class="signal-canvas" aria-hidden="true"></canvas>

    <div class="backdrop" aria-hidden="true">
      <span class="glow glow-mint"></span>
      <span class="glow glow-amber"></span>
      <span class="grid-plane"></span>
      <span class="orbit orbit-one"></span>
      <span class="orbit orbit-two"></span>
      <span class="scan-beam"></span>
      <span class="noise"></span>
    </div>

    <div class="top-meta" aria-hidden="true">
      <span class="meta-brand">SMART / AI</span>
      <span class="meta-rule"></span>
      <span>INTELLIGENCE SYSTEM · 01</span>
    </div>

    <div class="login-box">
      <div class="brand">
        <span class="brand-mark">S</span>
        <span class="brand-name">AI WORKSPACE</span>
        <span class="system-status">
          <i></i>
          ONLINE
        </span>
      </div>

      <div class="login-header">
        <p class="eyebrow">THINK FASTER · GO FURTHER</p>
        <h1>SmartAI</h1>
        <p>欢迎回来，继续与你的 AI 助手并肩思考。</p>
      </div>

      <a-form
        ref="formRef"
        :model="formState"
        :rules="rules"
        class="login-form"
        @finish="handleLogin"
      >
        <a-form-item name="username">
          <a-input
            v-model:value="formState.username"
            size="large"
            placeholder="请输入用户名或邮箱"
            @press-enter="handleLogin"
          >
            <template #prefix>
              <UserOutlined />
            </template>
          </a-input>
        </a-form-item>

        <a-form-item name="password">
          <a-input-password
            v-model:value="formState.password"
            size="large"
            placeholder="请输入密码"
            @press-enter="handleLogin"
          >
            <template #prefix>
              <LockOutlined />
            </template>
          </a-input-password>
        </a-form-item>

        <a-form-item>
          <a-button
            type="primary"
            size="large"
            html-type="submit"
            :loading="loading"
            block
            class="login-button"
          >
            {{ loading ? '登录中...' : '登录' }}
          </a-button>
        </a-form-item>

        <div class="login-footer">
          <a @click="showRegister = true">立即注册</a>
          <a href="#">忘记密码？</a>
        </div>
      </a-form>
    </div>

    <div class="bottom-meta" aria-hidden="true">
      <span>SECURE ACCESS</span>
      <span class="signal-bars">
        <i></i>
        <i></i>
        <i></i>
        <i></i>
      </span>
      <span>AI CORE ACTIVE</span>
    </div>

    <!-- 注册模态框 -->
    <a-modal
      v-model:open="showRegister"
      title="用户注册"
      :confirm-loading="registerLoading"
      @ok="handleRegister"
    >
      <a-form ref="registerFormRef" :model="registerForm" :rules="registerRules">
        <a-form-item label="用户名" name="username">
          <a-input v-model:value="registerForm.username" />
        </a-form-item>

        <a-form-item label="邮箱" name="email">
          <a-input v-model:value="registerForm.email" />
        </a-form-item>

        <a-form-item label="密码" name="password">
          <a-input-password v-model:value="registerForm.password" />
        </a-form-item>

        <a-form-item label="确认密码" name="confirmPassword">
          <a-input-password v-model:value="registerForm.confirmPassword" />
        </a-form-item>
      </a-form>
    </a-modal>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted, onBeforeUnmount } from 'vue'
import { UserOutlined, LockOutlined } from '@ant-design/icons-vue'
import { message } from 'ant-design-vue'
import { useRouter } from 'vue-router'
import { useUserStore } from '@/stores/user'
import api from '@/api/auth'
import CryptoJS from 'crypto-js'
const router = useRouter()
const userStore = useUserStore()
const formRef = ref()
const registerFormRef = ref()
const loading = ref(false)
const registerLoading = ref(false)
const showRegister = ref(false)
const signalCanvasRef = ref()
let stopSignalScene = null

const createSignalScene = (canvas) => {
  const context = canvas.getContext('2d')
  if (!context) return () => {}

  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches
  let width = 0
  let height = 0
  let frameId = 0
  let streams = []

  const makeStream = () => ({
    x: Math.random() * width,
    y: Math.random() * height,
    length: 36 + Math.random() * 130,
    speed: 0.18 + Math.random() * 0.55,
    bend: (Math.random() - 0.5) * 0.024,
    phase: Math.random() * Math.PI * 2,
    warm: Math.random() > 0.84,
    alpha: 0.08 + Math.random() * 0.2
  })

  const resize = () => {
    const rect = canvas.getBoundingClientRect()
    const dpr = Math.min(window.devicePixelRatio || 1, 2)

    width = Math.max(1, rect.width)
    height = Math.max(1, rect.height)
    canvas.width = Math.round(width * dpr)
    canvas.height = Math.round(height * dpr)
    context.setTransform(dpr, 0, 0, dpr, 0, 0)
    context.lineCap = 'round'

    const count = Math.min(90, Math.max(30, Math.round(width / 22)))
    streams = Array.from({ length: count }, makeStream)

    if (reduceMotion) render(0)
  }

  const render = (time) => {
    context.clearRect(0, 0, width, height)
    context.globalCompositeOperation = 'lighter'

    const flow = time * 0.00032

    streams.forEach((stream) => {
      const angle = Math.sin((stream.y + stream.phase * 70) * 0.006 + flow) * 0.5
      const dx = Math.cos(angle)
      const dy = Math.sin(angle)
      const tailX = stream.x - dx * stream.length
      const tailY =
        stream.y - dy * stream.length + Math.sin(flow + stream.phase) * stream.length * 0.08
      const controlX = stream.x - dx * stream.length * 0.52
      const controlY =
        stream.y -
        dy * stream.length * 0.52 +
        Math.sin(flow * 1.3 + stream.phase) * stream.length * stream.bend

      const gradient = context.createLinearGradient(tailX, tailY, stream.x, stream.y)
      gradient.addColorStop(0, 'rgba(105, 240, 190, 0)')
      gradient.addColorStop(
        0.7,
        stream.warm
          ? `rgba(255, 187, 105, ${stream.alpha * 0.5})`
          : `rgba(105, 240, 190, ${stream.alpha * 0.6})`
      )
      gradient.addColorStop(
        1,
        stream.warm
          ? `rgba(255, 199, 126, ${stream.alpha})`
          : `rgba(135, 255, 208, ${stream.alpha})`
      )

      context.beginPath()
      context.moveTo(tailX, tailY)
      context.quadraticCurveTo(controlX, controlY, stream.x, stream.y)
      context.strokeStyle = gradient
      context.lineWidth = stream.warm ? 0.75 : 0.95
      context.stroke()

      context.fillStyle = stream.warm
        ? `rgba(255, 199, 126, ${stream.alpha * 1.5})`
        : `rgba(149, 255, 214, ${stream.alpha * 1.4})`
      context.fillRect(stream.x, stream.y, 1.2, 1.2)

      if (!reduceMotion) {
        stream.x += dx * stream.speed
        stream.y += dy * stream.speed + Math.sin(flow + stream.phase) * 0.018

        if (
          stream.x > width + stream.length ||
          stream.y < -stream.length ||
          stream.y > height + stream.length
        ) {
          stream.x = -stream.length - Math.random() * width * 0.25
          stream.y = Math.random() * height
        }
      }
    })

    if (!reduceMotion) frameId = requestAnimationFrame(render)
  }

  resize()
  window.addEventListener('resize', resize)
  if (!reduceMotion) frameId = requestAnimationFrame(render)

  return () => {
    cancelAnimationFrame(frameId)
    window.removeEventListener('resize', resize)
  }
}

onMounted(() => {
  if (signalCanvasRef.value) {
    stopSignalScene = createSignalScene(signalCanvasRef.value)
  }
})

onBeforeUnmount(() => {
  stopSignalScene?.()
})

// 登录表单数据
const formState = reactive({
  username: '',
  password: ''
})

// 登录表单规则
const rules = {
  username: [{ required: true, message: '请输入用户名或邮箱' }],
  password: [{ required: true, message: '请输入密码' }]
}

// 注册表单数据
const registerForm = reactive({
  username: '',
  email: '',
  password: '',
  confirmPassword: ''
})

// 注册表单规则
const registerRules = {
  username: [{ required: true, message: '请输入用户名' }],
  email: [
    { required: true, message: '请输入邮箱' },
    { type: 'email', message: '请输入有效的邮箱地址' }
  ],
  password: [
    { required: true, message: '请输入密码' },
    { min: 6, message: '密码至少6位' }
  ],
  confirmPassword: [
    { required: true, message: '请确认密码' },
    {
      validator: (_, value) => {
        if (value && value !== registerForm.password) {
          return Promise.reject('两次输入的密码不一致')
        }
        return Promise.resolve()
      }
    }
  ]
}

// 处理登录
const handleLogin = async () => {
  try {
    loading.value = true
    await formRef.value.validate()

    // 对密码进行SHA256哈希处理
    const hashedPassword = CryptoJS.SHA256(formState.password).toString()

    const res = await api.login({
      username: formState.username,
      password: hashedPassword
    })

    if (res.success) {
      userStore.setToken(res.data.token)
      userStore.setUserInfo(res.data.user)

      message.success('登录成功')
      router.push('/chat')
    } else {
      message.error(res.message || '登录失败')
    }
  } catch (err) {
    console.error('登录错误:', err)
    message.error('登录失败，请检查用户名和密码')
  } finally {
    loading.value = false
  }
}

// 处理注册
const handleRegister = async () => {
  try {
    registerLoading.value = true
    await registerFormRef.value.validate()

    // 对密码进行SHA256哈希处理
    const hashedPassword = CryptoJS.SHA256(registerForm.password).toString()

    const res = await api.register({
      username: registerForm.username,
      email: registerForm.email,
      password: hashedPassword
    })

    if (res.success) {
      message.success('注册成功')
      showRegister.value = false
      // 清空注册表单
      Object.keys(registerForm).forEach((key) => {
        registerForm[key] = ''
      })
    } else {
      message.error(res.message || '注册失败')
    }
  } catch (err) {
    console.error('注册错误:', err)
    message.error('注册失败')
  } finally {
    registerLoading.value = false
  }
}
</script>

<style scoped lang="stylus">
.login-page
  position relative
  display flex
  align-items center
  justify-content center
  box-sizing border-box
  width 100%
  height 100vh
  height 100dvh
  min-height 0
  padding clamp(20px, 4vw, 56px)
  overflow hidden
  isolation isolate
  color #edf8f3
  background radial-gradient(circle at 50% 44%, rgba(96, 143, 124, 0.28), transparent 48%), #1a2922
  font-family "Bahnschrift", "Avenir Next", "PingFang SC", "Microsoft YaHei", sans-serif
  scrollbar-width none

  &::-webkit-scrollbar
    display none

  &::before
    content ""
    position absolute
    inset 0
    z-index 2
    pointer-events none
    background radial-gradient(circle at 50% 46%, transparent 18%, rgba(10, 18, 14, 0.06) 68%, rgba(10, 18, 14, 0.3) 100%)

  .signal-canvas
    position absolute
    inset 0
    z-index 1
    width 100%
    height 100%
    pointer-events none
    opacity 0.86

  .backdrop
    position absolute
    inset 0
    z-index 0
    overflow hidden
    pointer-events none

    .glow
      position absolute
      border-radius 50%
      filter blur(90px)
      opacity 0.42
      animation glow-pulse 9s ease-in-out infinite alternate

      &.glow-mint
        left -15vw
        bottom -28vw
        width 58vw
        height 58vw
        background rgba(61, 232, 168, 0.56)

      &.glow-amber
        top -22vw
        right -12vw
        width 42vw
        height 42vw
        background rgba(229, 155, 81, 0.4)
        animation-delay -4s

    .grid-plane
      position absolute
      left -30%
      bottom -47%
      width 160%
      height 96%
      transform perspective(560px) rotateX(66deg)
      transform-origin 50% 100%
      background-image linear-gradient(rgba(118, 244, 194, 0.12) 1px, transparent 1px), linear-gradient(90deg, rgba(118, 244, 194, 0.12) 1px, transparent 1px)
      background-size 54px 54px
      mask-image linear-gradient(to top, #000 16%, transparent 82%)
      -webkit-mask-image linear-gradient(to top, #000 16%, transparent 82%)
      opacity 0.75
      animation grid-flow 10s linear infinite

    .orbit
      position absolute
      aspect-ratio 1
      border 1px solid rgba(126, 246, 198, 0.08)
      border-radius 50%

      &::before
        content ""
        position absolute
        inset -1px
        border-radius 50%
        background conic-gradient(from 110deg, transparent 0 66%, rgba(135, 255, 207, 0.72) 72%, rgba(135, 255, 207, 0.08) 79%, transparent 84%)
        mask radial-gradient(farthest-side, transparent calc(100% - 2px), #000 calc(100% - 1px))
        -webkit-mask radial-gradient(farthest-side, transparent calc(100% - 2px), #000 calc(100% - 1px))
        animation orbit-spin 28s linear infinite

      &.orbit-one
        top -33vw
        right -18vw
        width 66vw

      &.orbit-two
        left -20vw
        bottom -42vw
        width 74vw
        border-color rgba(255, 186, 101, 0.07)

        &::before
          background conic-gradient(from 220deg, transparent 0 72%, rgba(255, 188, 104, 0.42) 78%, transparent 84%)
          animation orbit-spin 36s linear infinite reverse

    .scan-beam
      position absolute
      top -30%
      left 0
      width 100%
      height 28%
      background linear-gradient(to bottom, transparent 0%, rgba(111, 245, 191, 0.025) 35%, rgba(118, 250, 197, 0.12) 50%, rgba(111, 245, 191, 0.02) 65%, transparent 100%)
      filter blur(1px)
      animation scan-screen 12s cubic-bezier(0.45, 0, 0.55, 1) infinite

    .noise
      position absolute
      inset 0
      opacity 0.12
      background-image radial-gradient(rgba(221, 255, 242, 0.5) 0.5px, transparent 0.7px)
      background-size 5px 5px
      mix-blend-mode soft-light

  .top-meta,
  .bottom-meta
    position absolute
    z-index 3
    display flex
    align-items center
    color rgba(201, 229, 216, 0.7)
    font-family "Cascadia Code", "SFMono-Regular", Consolas, monospace
    font-size 9px
    letter-spacing 0.16em

  .top-meta
    top clamp(18px, 3vw, 38px)
    left clamp(20px, 3.4vw, 52px)
    gap 14px

    .meta-brand
      color rgba(221, 247, 236, 0.78)
      font-weight 600

    .meta-rule
      width 38px
      height 1px
      background linear-gradient(90deg, rgba(126, 248, 199, 0.7), transparent)

  .bottom-meta
    right clamp(20px, 3.4vw, 52px)
    bottom clamp(18px, 3vw, 38px)
    gap 14px

    .signal-bars
      display flex
      align-items flex-end
      gap 2px
      height 11px

      i
        display block
        width 2px
        background #72e8b7
        border-radius 1px
        animation signal-bars 1.6s ease-in-out infinite alternate

        &:nth-child(1)
          height 4px
          animation-delay -0.8s

        &:nth-child(2)
          height 7px
          animation-delay -0.35s

        &:nth-child(3)
          height 10px
          animation-delay -1.1s

        &:nth-child(4)
          height 6px
          animation-delay -0.6s

  .login-box
    position relative
    z-index 3
    box-sizing border-box
    width 430px
    max-width calc(100vw - 32px)
    max-height calc(100dvh - 40px)
    padding 38px 38px 30px
    overflow-y auto
    color #edf8f3
    background linear-gradient(145deg, rgba(39, 57, 50, 0.95), rgba(25, 39, 33, 0.96))
    border 1px solid rgba(153, 244, 207, 0.27)
    border-radius 18px
    box-shadow 0 40px 90px rgba(0, 0, 0, 0.3), 0 0 0 1px rgba(255, 255, 255, 0.025) inset, 0 1px 0 rgba(255, 255, 255, 0.08) inset
    backdrop-filter blur(28px) saturate(1.25)
    scrollbar-width none

    &::-webkit-scrollbar
      display none

    &::before
      content ""
      position absolute
      top -1px
      left 50px
      right 50px
      height 1px
      background linear-gradient(90deg, transparent, rgba(126, 248, 199, 0.86), transparent)
      animation accent-breathe 4s ease-in-out infinite

    &::after
      content ""
      position absolute
      top 15px
      right 15px
      width 17px
      height 17px
      border-top 1px solid rgba(132, 246, 200, 0.36)
      border-right 1px solid rgba(132, 246, 200, 0.36)

    .brand
      display flex
      align-items center
      gap 11px
      margin-bottom 31px

      .brand-mark
        position relative
        display inline-flex
        flex 0 0 auto
        align-items center
        justify-content center
        width 36px
        height 36px
        color #8df4c7
        font-family "Cascadia Code", Consolas, monospace
        font-size 16px
        font-weight 600
        background rgba(103, 235, 179, 0.035)
        border 1px solid rgba(122, 242, 192, 0.3)
        border-radius 9px
        box-shadow 0 0 22px rgba(70, 229, 164, 0.08) inset

        &::after
          content ""
          position absolute
          right -3px
          bottom -3px
          width 6px
          height 6px
          background #72edb9
          border 2px solid #0a1411
          border-radius 50%
          box-shadow 0 0 12px rgba(114, 237, 185, 0.65)

      .brand-name
        flex 1
        color rgba(222, 242, 233, 0.82)
        font-family "Cascadia Code", "SFMono-Regular", Consolas, monospace
        font-size 9px
        font-weight 600
        letter-spacing 0.17em
        white-space nowrap

      .system-status
        display inline-flex
        align-items center
        gap 6px
        padding 5px 8px
        color rgba(135, 243, 197, 0.74)
        font-family "Cascadia Code", "SFMono-Regular", Consolas, monospace
        font-size 8px
        letter-spacing 0.14em
        background rgba(93, 222, 168, 0.035)
        border 1px solid rgba(120, 238, 189, 0.13)
        border-radius 999px

        i
          width 5px
          height 5px
          background #73eab7
          border-radius 50%
          box-shadow 0 0 8px rgba(115, 234, 183, 0.8)
          animation status-pulse 2s ease-in-out infinite

    .login-header
      margin-bottom 27px

      .eyebrow
        margin-bottom 9px
        color rgba(114, 235, 185, 0.72)
        font-family "Cascadia Code", "SFMono-Regular", Consolas, monospace
        font-size 9px
        font-weight 500
        letter-spacing 0.14em

      h1
        margin 0 0 9px
        color #f3faf7
        font-family "Bahnschrift", "Avenir Next", "PingFang SC", sans-serif
        font-size clamp(36px, 5vw, 43px)
        font-weight 600
        line-height 1.05
        letter-spacing -0.045em

      p
        margin 0
        color #aac2b7
        font-size 13px
        line-height 1.65

    .login-form
      :deep(.ant-form-item)
        margin-bottom 17px

      :deep(.ant-input-affix-wrapper),
      :deep(.ant-input)
        color #e7f5ef
        background #21332b
        border-color rgba(165, 217, 194, 0.2)
        border-radius 9px
        box-shadow 0 1px 0 rgba(255, 255, 255, 0.025) inset
        transition border-color 0.22s ease, box-shadow 0.22s ease, background-color 0.22s ease

      :deep(.ant-input-affix-wrapper)
        min-height 50px
        padding 7px 14px

      :deep(.ant-input)
        font-size 14px

      :deep(.ant-input::placeholder)
        color #71887e

      :deep(.ant-input-affix-wrapper:hover),
      :deep(.ant-input:hover)
        background #263a31
        border-color rgba(139, 235, 192, 0.32)

      :deep(.ant-input-affix-wrapper-focused),
      :deep(.ant-input-affix-wrapper:focus-within),
      :deep(.ant-input:focus)
        background #293f35
        border-color rgba(126, 241, 193, 0.68)
        box-shadow 0 0 0 3px rgba(98, 232, 176, 0.08), 0 0 24px rgba(65, 218, 157, 0.04)

      :deep(.ant-input-prefix)
        margin-right 10px
        color #6d887d

      :deep(.ant-input-password-icon)
        color #627c71

      .login-button
        height 50px
        margin-top 6px
        color #04100b
        font-family "Bahnschrift", "PingFang SC", sans-serif
        font-size 14px
        font-weight 600
        letter-spacing 0.12em
        background linear-gradient(100deg, #79e8b8, #baf6d7)
        border none
        border-radius 9px
        box-shadow 0 0 30px rgba(90, 233, 173, 0.14), 0 1px 0 rgba(255, 255, 255, 0.46) inset
        transition transform 0.2s ease, box-shadow 0.2s ease, filter 0.2s ease

        &:hover,
        &:focus
          color #04100b
          background linear-gradient(100deg, #8af3c5, #c8fbe2)
          border none
          box-shadow 0 0 38px rgba(102, 240, 182, 0.23), 0 1px 0 rgba(255, 255, 255, 0.55) inset
          transform translateY(-1px)

        &:active
          transform translateY(1px)

    .login-footer
      display flex
      align-items center
      justify-content flex-start
      gap 24px
      margin-top 18px
      padding-top 16px
      border-top 1px solid rgba(160, 205, 185, 0.09)

      a
        color #809c91
        cursor pointer
        font-size 12px
        font-weight 500
        text-decoration none
        transition color 0.2s ease

        &:hover
          color #88f0c3

  @media (max-width: 640px)
    padding 16px

    .top-meta
      top 18px
      left 18px

      span:last-child
        display none

    .bottom-meta
      display none

    .backdrop
      .glow-mint
        left -55vw
        bottom -20vw
        width 110vw
        height 110vw

      .glow-amber
        top -18vw
        right -38vw
        width 90vw
        height 90vw

      .orbit-one
        top -36vw
        right -50vw
        width 120vw

      .orbit-two
        left -65vw
        bottom -80vw
        width 160vw

      .grid-plane
        left -80%
        bottom -35%
        width 260%
        height 70%

    .login-box
      width 430px
      max-width calc(100vw - 32px)
      max-height calc(100dvh - 32px)
      padding 30px 24px 26px
      border-radius 16px

      .brand
        margin-bottom 24px

      .login-header
        margin-bottom 22px

        h1
          font-size 36px

  @media (max-height: 700px)
    .top-meta
      top 14px

    .bottom-meta
      bottom 14px

    .login-box
      padding 24px 30px 22px
      max-height calc(100dvh - 24px)

      .brand
        margin-bottom 18px

      .login-header
        margin-bottom 18px

        h1
          font-size 34px

        p
          font-size 12px

      .login-form
        :deep(.ant-form-item)
          margin-bottom 13px

        :deep(.ant-input-affix-wrapper)
          min-height 46px

        .login-button
          height 46px

      .login-footer
        margin-top 13px
        padding-top 12px

  @media (max-height: 570px)
    .top-meta,
    .bottom-meta
      display none

    .login-box
      padding 20px 24px 18px

      .brand
        margin-bottom 14px

      .login-header
        margin-bottom 14px

        .eyebrow
          margin-bottom 5px

        h1
          margin-bottom 3px
          font-size 30px

        p
          display none

  @keyframes grid-flow
    from
      background-position 0 0, 0 0
    to
      background-position 0 54px, 54px 0

  @keyframes orbit-spin
    to
      transform rotate(360deg)

  @keyframes glow-pulse
    from
      opacity 0.16
      transform scale(0.94)
    to
      opacity 0.28
      transform scale(1.06)

  @keyframes scan-screen
    0%
      transform translateY(0)
      opacity 0
    12%
      opacity 0.8
    75%
      opacity 0.46
    100%
      transform translateY(520%)
      opacity 0

  @keyframes accent-breathe
    0%,
    100%
      opacity 0.4
    50%
      opacity 1

  @keyframes status-pulse
    0%,
    100%
      opacity 0.45
      transform scale(0.85)
    50%
      opacity 1
      transform scale(1.15)

  @keyframes signal-bars
    from
      opacity 0.3
      transform scaleY(0.55)
    to
      opacity 0.9
      transform scaleY(1)

  @media (prefers-reduced-motion: reduce)
    .signal-canvas,
    .glow,
    .grid-plane,
    .orbit::before,
    .scan-beam,
    .login-box::before,
    .system-status i,
    .signal-bars i
      animation none
</style>
