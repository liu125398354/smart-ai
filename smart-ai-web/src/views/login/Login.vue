<template>
  <div class="login-container">
    <div class="ambient" aria-hidden="true">
      <span class="sun"></span>
      <span class="contour"></span>
      <span class="leaf"></span>
      <span class="paper-grain"></span>
    </div>

    <div class="login-box">
      <div class="brand">
        <span class="brand-mark">S</span>
        <span class="brand-name">SMART / AI</span>
      </div>

      <div class="login-header">
        <p class="eyebrow">A QUIET SPACE FOR IDEAS</p>
        <h1>SmartAI</h1>
        <p>欢迎回来，继续把想法变成答案。</p>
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
          <a href="#" style="margin-left: 20px">忘记密码？</a>
        </div>
      </a-form>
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
import { ref, reactive } from 'vue'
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
.login-container
  position relative
  display flex
  justify-content center
  align-items center
  box-sizing border-box
  min-height 100svh
  padding clamp(24px, 5vw, 72px)
  overflow hidden
  isolation isolate
  font-family "Avenir Next", "PingFang SC", "Microsoft YaHei", sans-serif
  background-color #ebe4d6
  background-image linear-gradient(rgba(55, 76, 58, 0.055) 1px, transparent 1px), linear-gradient(90deg, rgba(55, 76, 58, 0.04) 1px, transparent 1px), radial-gradient(circle at 84% 12%, rgba(224, 154, 105, 0.38), transparent 30%), radial-gradient(circle at 8% 88%, rgba(83, 105, 84, 0.24), transparent 34%)
  background-size 42px 42px, 42px 42px, auto, auto

  &::before
    content ""
    position absolute
    inset 0
    z-index -2
    opacity 0.32
    background linear-gradient(105deg, transparent 0 48%, rgba(255, 255, 255, 0.42) 48.1% 48.4%, transparent 48.5%), linear-gradient(18deg, transparent 0 71%, rgba(70, 58, 43, 0.18) 71.1% 71.3%, transparent 71.4%)

  .ambient
    position absolute
    inset 0
    z-index -1
    overflow hidden
    pointer-events none

    .sun
      position absolute
      top clamp(-260px, -24vw, -120px)
      right clamp(-240px, -14vw, -90px)
      width clamp(300px, 44vw, 660px)
      aspect-ratio 1
      border-radius 50%
      background #d97750
      box-shadow 0 0 0 24px rgba(217, 119, 80, 0.08), 0 0 0 74px rgba(217, 119, 80, 0.035)
      animation sun-breathe 18s ease-in-out infinite alternate

    .contour
      position absolute
      left clamp(-620px, -38vw, -280px)
      bottom clamp(-650px, -50vw, -320px)
      width clamp(620px, 94vw, 1280px)
      aspect-ratio 1
      border-radius 46% 54% 48% 52%
      background repeating-radial-gradient(circle at 50% 50%, transparent 0 20px, rgba(57, 79, 61, 0.15) 21px 22px, transparent 23px 42px)
      transform rotate(-11deg)
      opacity 0.82
      animation contour-drift 24s ease-in-out infinite alternate

    .leaf
      position absolute
      left clamp(-90px, -5vw, -28px)
      top 18%
      width clamp(150px, 18vw, 260px)
      height clamp(90px, 11vw, 158px)
      border 1px solid rgba(62, 83, 64, 0.42)
      border-radius 88% 12% 78% 22%
      background rgba(213, 221, 201, 0.54)
      transform rotate(24deg)
      box-shadow inset 22px -18px 0 rgba(255, 255, 255, 0.12)
      animation leaf-sway 20s ease-in-out infinite alternate

    .paper-grain
      position absolute
      inset 0
      opacity 0.34
      background-image radial-gradient(rgba(40, 47, 38, 0.16) 0.55px, transparent 0.7px)
      background-size 6px 6px
      mix-blend-mode multiply

  .login-box
    position relative
    box-sizing border-box
    width 100%
    max-width 430px
    padding clamp(30px, 4.4vw, 48px)
    color #302e28
    background rgba(255, 252, 244, 0.94)
    border 1px solid rgba(58, 61, 48, 0.6)
    border-radius 26px 8px 26px 8px
    box-shadow 14px 16px 0 rgba(73, 66, 52, 0.1), 0 32px 70px rgba(70, 56, 40, 0.16)
    animation card-arrive 0.8s cubic-bezier(0.22, 1, 0.36, 1) both

    &::after
      content ""
      position absolute
      top 14px
      right 14px
      width 28px
      height 1px
      background #536b56
      box-shadow 0 6px 0 rgba(83, 107, 86, 0.38), 0 12px 0 rgba(83, 107, 86, 0.18)
      transform rotate(45deg)

    .brand
      display flex
      align-items center
      gap 10px
      margin-bottom clamp(24px, 4vw, 38px)

      .brand-mark
        display inline-flex
        align-items center
        justify-content center
        width 34px
        height 34px
        color #f7f1e5
        font-family Georgia, "Songti SC", serif
        font-size 18px
        font-style italic
        line-height 1
        background #33493b
        border-radius 50% 50% 50% 8px
        transform rotate(-7deg)

      .brand-name
        color #627064
        font-size 10px
        font-weight 700
        letter-spacing 0.2em

    .login-header
      margin-bottom 28px

      .eyebrow
        margin-bottom 9px
        color #ad6749
        font-size 10px
        font-weight 700
        letter-spacing 0.17em

      h1
        margin 0 0 8px
        color #292d26
        font-family Georgia, "Songti SC", "STSong", serif
        font-size clamp(34px, 5vw, 42px)
        font-weight 500
        line-height 1.08
        letter-spacing -0.035em

      p
        margin 0
        color #726d62
        font-size 14px
        line-height 1.7

    .login-form
      :deep(.ant-form-item)
        margin-bottom 18px

      :deep(.ant-input-affix-wrapper),
      :deep(.ant-input)
        color #2e332d
        background rgba(249, 245, 236, 0.76)
        border-color #d0c8b9
        border-radius 7px
        box-shadow none
        transition border-color 0.2s ease, box-shadow 0.2s ease, background-color 0.2s ease

      :deep(.ant-input-affix-wrapper)
        min-height 50px
        padding 7px 14px

      :deep(.ant-input)
        font-size 14px

      :deep(.ant-input::placeholder)
        color #a49c8e

      :deep(.ant-input-affix-wrapper:hover),
      :deep(.ant-input:hover)
        background rgba(255, 252, 245, 0.9)
        border-color #9c927f

      :deep(.ant-input-affix-wrapper-focused),
      :deep(.ant-input-affix-wrapper:focus-within),
      :deep(.ant-input:focus)
        background #fffdf8
        border-color #536c57
        box-shadow 0 0 0 3px rgba(83, 108, 87, 0.12)

      :deep(.ant-input-prefix)
        margin-right 10px
        color #7a8479

      .login-button
        height 50px
        margin-top 6px
        color #fffaf0
        font-size 15px
        font-weight 600
        letter-spacing 0.06em
        background #34493b
        border-color #34493b
        border-radius 7px
        box-shadow 0 4px 0 #9a684f
        transition transform 0.18s ease, box-shadow 0.18s ease, background-color 0.18s ease

        &:hover,
        &:focus
          background #293d31
          border-color #293d31
          box-shadow 0 5px 0 #9a684f
          transform translateY(-1px)

        &:active
          box-shadow 0 2px 0 #9a684f
          transform translateY(2px)

    .login-footer
      display flex
      align-items center
      justify-content flex-start
      gap 24px
      margin-top 20px
      padding-top 18px
      border-top 1px solid rgba(104, 96, 81, 0.18)

      a
        color #8c5038
        cursor pointer
        font-size 13px
        font-weight 600
        text-decoration none

        &:hover
          color #3f5946
          text-decoration underline
          text-underline-offset 4px

  @media (max-width: 640px)
    align-items flex-end
    padding 16px

    .ambient
      .sun
        top -170px
        right -170px
        width 360px

      .leaf
        left -78px
        top 13%

      .contour
        left -450px
        bottom -520px
        width 920px

    .login-box
      max-width 100%
      padding 30px 24px 26px
      border-radius 24px 8px 24px 8px
      box-shadow 8px 10px 0 rgba(73, 66, 52, 0.09), 0 24px 54px rgba(70, 56, 40, 0.15)

  @keyframes sun-breathe
    from
      transform scale(0.98)
    to
      transform scale(1.035)

  @keyframes contour-drift
    from
      transform rotate(-11deg) translate3d(0, 0, 0)
    to
      transform rotate(-8deg) translate3d(22px, -12px, 0)

  @keyframes leaf-sway
    from
      transform rotate(24deg) translate3d(0, 0, 0)
    to
      transform rotate(18deg) translate3d(10px, 12px, 0)

  @keyframes card-arrive
    from
      opacity 0
      transform translateY(18px)
    to
      opacity 1
      transform translateY(0)

  @media (prefers-reduced-motion: reduce)
    .sun,
    .contour,
    .leaf,
    .login-box
      animation none
</style>
