<template>
  <div class="chat-container">
    <div class="chat-list" :class="{ 'list-hide': listShow === false }">
      <div class="top-new">
        <a-button type="dashed" @click="createConversation">开启新对话</a-button>
      </div>
      <ul class="list">
        <li
          v-for="(item, index) in conversationsList"
          :key="index"
          class="conversation"
          :class="{ selected: item.conversationId === selectedConversationId }"
          @click="selectConversation(item.conversationId)"
        >
          <MessageOutlined />
          <div
            v-if="item.conversationId !== selectedConversationId || !isEdit"
            v-ellipsis-title
            class="part-text"
          >
            {{ item.conversationName }}
          </div>
          <a-input
            v-if="item.conversationId === selectedConversationId && isEdit"
            ref="nameInput"
            v-model:value="item.conversationName"
            @blur="inputBlur(index, item)"
            @press-enter="inputEnter(index, item)"
          />
          <EditOutlined
            v-if="item.conversationId === selectedConversationId && !isEdit"
            @click.stop="editConversationName(index, item)"
          />
          <DeleteOutlined
            v-if="item.conversationId === selectedConversationId && !isEdit"
            @click="showDeleteConfirm(index, item.conversationId)"
          />
          <SaveOutlined v-if="item.conversationId === selectedConversationId && isEdit" />
        </li>
      </ul>
    </div>
    <div class="chat-record">
      <div class="toggle-container">
        <LeftOutlined v-if="listShow" class="toggle-btn" @click="toggleBtn('left')" />
        <RightOutlined v-else class="toggle-btn" @click="toggleBtn('right')" />
      </div>
      <div class="chat-agent">
        <a-button type="default" @click="toggleChartAgent">
          {{ showChartAgent ? '关闭图表智能体' : '开启图表智能体' }}
        </a-button>
        <span v-if="showChartAgent" class="agent-hint">已开启：直接用自然语言描述要画的图表</span>
      </div>
      <div v-if="messageList.length === 0" class="no-message">
        你好，我是SmartAI，很高兴见到你！
      </div>
      <div v-else class="chat-wrapper">
        <ul class="chat-ul">
          <li v-for="(item, index) in messageList" :key="index" class="chat-item">
            <div v-if="item.role === 'user'" class="chat-right">
              <div>
                <span class="avatar my">我</span>
              </div>
              <div class="chat-right-content">
                <p class="chat-time chat-right-time">
                  {{ parseTime(item.createTime) }}
                </p>
                <mermaid-renderer class="chat-content" :content="item.content" />
                <div class="chat-copy">
                  <span class="copy" @click="copyText(item.content)">
                    <CopyOutlined />
                    复制
                  </span>
                  <span @click="startSpeech(item.content)">
                    <BellOutlined />
                    朗读
                  </span>
                </div>
              </div>
            </div>
            <div v-else class="chat-left">
              <div>
                <span class="avatar">AI</span>
              </div>
              <div class="chat-left-content">
                <p class="chat-time">
                  {{ parseTime(item.createTime) }}
                </p>
                <template v-if="item.isChart && item.chartPayload">
                  <chart-renderer
                    :type="item.chartPayload.type"
                    :options="item.chartPayload.options"
                    height="520px"
                    :initial-width="720"
                  />
                </template>
                <template v-else>
                  <mermaid-renderer class="chat-marked" :content="item.content" />
                </template>
                <div class="chat-copy">
                  <span class="copy" @click="copyText(item.content)">
                    <CopyOutlined />
                    复制
                  </span>
                  <span @click="startSpeech(item.content)">
                    <BellOutlined />
                    朗读
                  </span>
                </div>
              </div>
            </div>
          </li>
        </ul>
      </div>
      <div class="chat-bottom">
        <div class="chat-input">
          <a-textarea
            v-model:value="text"
            placeholder="请输入内容"
            :auto-size="{ minRows: 1, maxRows: 2 }"
            @keydown="handleKeyDown($event)"
          />
        </div>
        <div class="chat-send">
          <a-button :disabled="sendDisabled" type="primary" shape="round" @click="sendMessage">
            <template #icon>
              <SendOutlined />
            </template>
            发送
          </a-button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed, nextTick, defineAsyncComponent } from 'vue'
import { useChatStore } from '@/stores/chat'
import { useUserStore } from '@/stores/user'
import { parseTime } from '@/utils'
import { BASE_URL } from '@/config/apiConfig'

import BScroll from 'better-scroll'
import {
  SendOutlined,
  CopyOutlined,
  BellOutlined,
  MessageOutlined,
  EditOutlined,
  DeleteOutlined,
  SaveOutlined,
  ExclamationCircleOutlined,
  LeftOutlined,
  RightOutlined
} from '@ant-design/icons-vue'
import { createVNode } from 'vue'
import { message, Modal } from 'ant-design-vue'

// import MarkdownRenderer from "@/components/MarkdownRenderer"
// import MermaidRenderer from '@/components/MermaidRenderer.vue'
// import ChartRenderer from '@/components/ChartRenderer.vue'
import chatApi from '@/api/chat'

const MermaidRenderer = defineAsyncComponent(() => import('@/components/MermaidRenderer.vue'))
const ChartRenderer = defineAsyncComponent(() => import('@/components/ChartRenderer.vue'))

const chatStore = useChatStore()
const userStore = useUserStore()
const chatScroll = ref(null)
const text = ref('')
const sendDisabled = ref(false)
const synthesis = ref(null)
const showChartAgent = ref(false)
let listShow = ref(true)
let isEdit = ref(false)
let isEnter = ref(false)
let nameInput = ref(null)
let currentName = ref('')
let lastHeight = ref(0) // 记录滚动视口高度
let lastScrollTime = ref(0) // 记录时间
const throttleInterval = ref(200) // 每 50ms 最多执行一次
let debounceTimer = ref(null) // 防抖

let controller = new AbortController()
let signal = controller.signal

const messageList = computed(() => chatStore.getMessageData)
const conversationsList = computed(() => chatStore.getConversationsData)
const selectedConversationId = computed(() => chatStore.getSelectedConversationId)
const userId = computed(() => userStore.getUserId)
const token = computed(() => userStore.getToken)

onMounted(async () => {
  chatStore.setMessage()
  try {
    await initConversationsList()
    await initChatMessages()
    chatStore.setSelectedConversationId(selectedConversationId.value)
    await scrollToSelectedPosition() // 数据列表加载选中后，再滚动
    import('@/stores/record').then((module) => {
      const recordStore = module.useRecordStore()
      recordStore.setEnableEllipsisObserver(true)
    }) // 设置初始化是否滚动完成的标志
  } catch (error) {
    console.error('加载列表失败:', error)
  }
  initScroll()
  initSpeech()
})

function initConversationsList() {
  return chatStore.getConversationsList({ userId: userId.value })
}

function initChatMessages() {
  return chatStore.getChatMessages({ userId: userId.value })
}

function initScroll() {
  if (messageList.value.length === 0) {
    console.log('return')
    return
  }
  nextTick(() => {
    chatScroll.value = new BScroll('.chat-wrapper', {
      click: true,
      scrollY: true,
      pullUpLoad: {
        threshold: 10 // 在上拉到超过底部 20px 时，触发 pullingUp 事件
      },
      pullDownRefresh: {
        //开启下拉刷新
        stop: 30, //刷新时离顶部停留的距离
        threshold: 40 //设置下拉事件触发的距离
      },
      // scrollbar: {
      //   fade: false,
      //   interactive: true
      // },
      probeType: 3,
      mouseWheel: true
      // eventPassthrough: "vertical"
    })
    // chatScroll.value.scrollTo(0, chatScroll.value.maxScrollY)
    // chatScroll.value.refresh()
    scrollBottom()
  })
}

function toggleChartAgent() {
  showChartAgent.value = !showChartAgent.value
}

function initSpeech() {
  if ('speechSynthesis' in window) {
    synthesis.value = new SpeechSynthesisUtterance()
    synthesis.value.onend = handleSpeechEnd()
  } else {
    message.error('抱歉，你的浏览器不支持文字转语音功能')
  }
}

// 尝试从包含多余文本的字符串中提取第一个合法的 JSON 对象（需包含 type 与 options）
function extractChartJson(text) {
  if (!text) return null
  // 去掉 ```json/``` 包裹
  let s = text.trim()
  if (s.startsWith('```') && s.endsWith('```')) {
    s = s.replace(/^```[a-zA-Z]*\n?/, '').replace(/```$/, '')
  }
  // 快速命中：整个就是 JSON
  try {
    const obj = JSON.parse(s)
    if (obj && obj.type && obj.options) return obj
  } catch (e) {
    /* empty */
  }
  // 正则扫描第一个大括号对象片段
  const candidates = []
  const stack = []
  for (let i = 0; i < s.length; i++) {
    const ch = s[i]
    if (ch === '{') stack.push(i)
    else if (ch === '}' && stack.length) {
      const start = stack.pop()
      if (stack.length === 0) {
        candidates.push(s.substring(start, i + 1))
        if (candidates.length >= 3) break // 最多尝试前三个
      }
    }
  }
  for (const part of candidates) {
    try {
      const obj = JSON.parse(part)
      if (obj && obj.type && obj.options) return obj
    } catch (e) {
      /* empty */
    }
  }
  return null
}

// 滚动到列表选中的位置
function scrollToSelectedPosition() {
  return new Promise((resolve) => {
    // 等待 DOM 渲染完成（例如 v-for 的 li 全部出来）
    setTimeout(() => {
      const target = document.querySelector('.selected')
      if (target) {
        target.scrollIntoView({
          behavior: 'smooth', // 平滑滚动
          block: 'start' // 将目标元素对齐到视口顶部
        })
      }
      // 平滑滚动是异步动画，这里延迟一点点等待动画结束
      // 包含缓冲时间，确保滚动完全稳定
      setTimeout(resolve, 500)
    }, 100)
  })
}

function handleKeyDown(event) {
  if (event.keyCode === 13) {
    event.preventDefault()
    this.sendMessage()
    return false
  }
}

async function sendMessage() {
  if (sendDisabled.value) {
    return
  }
  if (!text.value) {
    message.warning('请输入内容')
    return
  }
  sendDisabled.value = true
  let params = {
    conversationId: chatStore.selectedConversationId,
    userId: userId.value,
    role: 'user',
    content: text.value,
    createTime: new Date().getTime()
  }
  // 开启图表智能体则传标志，让后端切换到图表模式
  if (showChartAgent.value) {
    params.chartAgent = true
  }
  text.value = ''
  // let config = {
  //   onDownloadProgress({ event }) {
  //     console.log("下载进度-->", event)
  //     store.commit("updateMessage", {
  //       uuid: uuid,
  //       message: event.target.responseText
  //     })
  //     scrollBottom()
  //   }
  // }
  // chatApi.sendQianFan(params, config).then((res) => {
  //   sendDisabled.value = false
  // })
  try {
    const response = await fetch(`${BASE_URL}/qianfan/getQianFanMessage`, {
      signal,
      method: 'POST',
      headers: {
        'Content-Type': 'application/json', // 明确指定 JSON 格式
        Authorization: token.value ? `Bearer ${token.value}` : ''
      },
      body: JSON.stringify(params)
    })

    // 从响应头中提取新的 dialogId
    const newDialogId = response.headers.get('X-Dialog-ID')
    if (newDialogId) {
      console.log('New dialog ID:', newDialogId)
      params.conversationId = newDialogId
      initConversationsList()
      chatStore.setSelectedConversationId(newDialogId)
    }
    chatStore.addMessage(params)
    if (!chatScroll.value) {
      initScroll()
    }
    scrollToBottomThrottle()
    // 处理大模型返回出错的问题
    if (!response.ok) {
      message.error('服务器出现问题，稍后再试')
      sendDisabled.value = false
      return
    }
    const reader = response.body.getReader()
    const decoder = new TextDecoder()
    let done = false
    let totalMessage = ''

    while (!done) {
      const { value, done: doneReading } = await reader.read()
      done = doneReading
      const chunk = decoder.decode(value, { stream: true })

      // 这里将 chunk 直接输出，并累加
      totalMessage += chunk
      // 将内容逐步更新到页面
      chatStore.updateMessage({
        conversationId: params.conversationId,
        message: totalMessage
      })
      scrollToBottomThrottle()
    }
    // 如果是图表智能体，尝试解析模型的最终 JSON，并把最后一条 AI 文本替换为图表渲染
    if (showChartAgent.value) {
      try {
        const payload = extractChartJson(totalMessage)
        if (payload && payload.type && payload.options) {
          chatStore.convertLastAssistantToChart({
            conversationId: params.conversationId,
            chartPayload: payload
          })
          // 等消息节点渲染后，触发一次全局 resize，保证 ECharts 以正确宽度渲染
          nextTick(() => {
            requestAnimationFrame(() => {
              try {
                window.dispatchEvent(new Event('resize'))
              } catch (e) {
                /* empty */
              }
            })
          })
        }
      } catch (e) {
        console.warn('未能解析为图表配置，将保留文本输出', e)
      }
    }
    sendDisabled.value = false
  } catch (error) {
    if (error.name === 'AbortError') {
      console.log('请求被终止')
    } else {
      console.log('发生了其他错误', error)
    }
  }
  // let aaa = ""
  // if (eventSource) {
  //   eventSource.close()
  // }
  // eventSource = new EventSource("/api/qianfan/getQianFanMessage?content=" + params.content)
  // // 在连接成功时打印信息
  // eventSource.onopen = function() {
  //   console.log("SSE connection opened")
  // }
  // eventSource.onmessage = (e) => {
  //   const data = JSON.parse(e.data)
  //   aaa += data.text
  //   store.commit("updateMessage", {
  //     uuid: uuid,
  //     message: aaa
  //   })
  //   scrollBottom()
  // }
  // eventSource.onerror = (e) => {
  //   console.log("连接错误了！！！！")
  //   sendDisabled.value = false
  //   eventSource.close()  // 错误时关闭连接
  // }
  // eventSource.onclose = (e) => {
  //   console.log("关闭连接了！！！！")
  //   sendDisabled.value = false
  //   // 当连接关闭时，手动关闭 EventSource 防止重连
  //   eventSource.close()
  // }
}
// 创建新对话
function createConversation() {
  cancelRequest()
  chatStore.setSelectedConversationId(null)
  // 每次开始新对话时，messageList数据都会清空，scroll就不会起作用，
  // 所以将scroll置空，以便接下来对话中可以不重复的重新初始化
  chatScroll.value = null
}
// 选择对话
function selectConversation(id) {
  cancelRequest()
  chatStore.setSelectedConversationId(id)
  if (!chatScroll.value) {
    initScroll()
  }
  scrollBottom()
}

// 当用户切换对话时取消请求
function cancelRequest() {
  controller.abort()
  sendDisabled.value = false
  // 这里要创建新的 controller 实例，获取新的 signal，否则下一个请求发不出去了
  controller = new AbortController()
  signal = controller.signal
}

// 防抖 + 节流
function scrollToBottomThrottle() {
  // 节流部分：消息不断到达时，每隔 50ms 节流刷新一次滚动，保持实时跟随
  const now = Date.now()
  if (now - lastScrollTime.value >= throttleInterval.value) {
    lastScrollTime.value = now
    // 执行刷新和滚动操作
    nextTick(() => {
      chatScroll.value.refresh()
      chatScroll.value.scrollTo(0, chatScroll.value.maxScrollY)
    })
  }

  // 防抖部分：消息停止后，300ms 内无新消息 → 防抖触发最后一次滚动，确保滚到最底
  clearTimeout(debounceTimer.value)
  debounceTimer.value = setTimeout(() => {
    nextTick(() => {
      chatScroll.value.refresh()
      chatScroll.value.scrollTo(0, chatScroll.value.maxScrollY)
    })
  }, 300) // 消息流停止 300ms 后再执行
}

// 轮询计算高度，直到高度不再变化时，才去滚动到最底部
function scrollBottom() {
  nextTick(() => {
    const content = document.querySelector('.chat-wrapper')
    const height = content.scrollHeight
    if (height !== lastHeight.value) {
      lastHeight.value = height
      setTimeout(scrollBottom, 50)
    } else {
      chatScroll.value.refresh()
      chatScroll.value.scrollTo(0, chatScroll.value.maxScrollY)
    }
  })
}

function showDeleteConfirm(index, conversationId) {
  Modal.confirm({
    title: '你确认要删除当前对话吗？',
    icon: createVNode(ExclamationCircleOutlined),
    content: '删除后，对话不可恢复',
    okText: '删除',
    okType: 'danger',
    cancelText: '取消',
    onOk() {
      let params = {
        userId: userId.value,
        conversationId: conversationId
      }
      chatApi
        .delConversations(params)
        .then((res) => {
          if (res.code === 0) {
            chatStore.delConversationsData(index)
            chatStore.delMessage(conversationId)
            scrollBottom()
            message.success(res.message)
          }
        })
        .catch(() => {})
    },
    onCancel() {
      console.log('Cancel')
    }
  })
}

function editConversationName(index, item) {
  // 编辑对话名称时，需要将模式改为正在编辑的模式，且聚焦到当前的输入框，
  // 由于用ul li导致ref是一个数组，所以用nameInput.value[0]访问
  currentName.value = item.conversationName
  isEdit.value = true
  nextTick(() => {
    nameInput.value[0].focus()
  })
}

function inputBlur(index, item) {
  /**
   * 此处需要单独特殊处理：
   * 1、失焦过后，如果名称还是空的话，那就相当于默认没有做任何修改
   * 2、原因：这里不能像按回车一样给出"请输入对话名称"的提示，因为无论是点击切换到其他对话而失的焦
   * 还是点击到其他任何地方而失的焦，都不能让对话名称为空(否则页面看起来不符合用户需求)
   * */
  if (!item.conversationName.trim()) {
    item.conversationName = currentName.value
    isEdit.value = false
    return
  }
  // 点击回车过后，失焦事件就不执行了，否则调用两次修改接口
  if (isEnter.value) {
    isEnter.value = false
    return
  }
  inputEnter(index, item)
}

function inputEnter(index, item) {
  if (!item.conversationName.trim()) {
    message.warning('请输入对话名称')
    return
  }
  // 对话名称没有任何修改，则取消编辑的状态并返回，且不用发起请求
  if (item.conversationName === currentName.value) {
    isEdit.value = false
    return
  }
  isEnter.value = true
  isEdit.value = false
  let params = {
    userId: userId.value,
    conversationId: item.conversationId,
    newName: item.conversationName
  }
  chatApi
    .modifyConversationName(params)
    .then((res) => {
      if (res.code === 0) {
        message.success(res.message)
      }
    })
    .catch(() => {})
}

function copyText(text) {
  let input = document.createElement('textarea')
  input.setAttribute('readonly', 'readonly')
  input.value = text
  document.body.appendChild(input)
  input.select()
  if (document.execCommand('copy')) {
    document.execCommand('copy')
    message.success('复制成功')
  }
  document.body.removeChild(input)
}

function startSpeech(text) {
  stopSpeech()
  synthesis.value.text = text
  window.speechSynthesis.speak(synthesis.value)
}

function handleSpeechEnd() {
  console.log('语音朗读结束')
}

function stopSpeech() {
  window.speechSynthesis.cancel()
}

function toggleBtn(direction) {
  listShow.value = direction !== 'left'
}
</script>

<style scoped lang="stylus">
.chat-container
  position absolute
  inset 16px
  overflow hidden
  display flex
  min-width 0
  background rgba(23, 38, 31, 0.78)
  border 1px solid var(--sa-border)
  border-radius var(--sa-radius-lg)
  box-shadow var(--sa-shadow)
  backdrop-filter blur(22px) saturate(1.12)

  .list-hide
    flex 0 0 0 !important
    width 0 !important
    transform translateX(-260px)
    opacity 0
    transition flex-basis 0.3s var(--sa-ease), width 0.3s var(--sa-ease), transform 0.3s var(--sa-ease), opacity 0.2s ease

  .chat-list
    position relative
    flex 0 0 276px
    width 276px
    min-width 0
    overflow hidden
    background rgba(28, 45, 37, 0.76)
    transition flex-basis 0.3s var(--sa-ease), width 0.3s var(--sa-ease), transform 0.3s var(--sa-ease), opacity 0.2s ease

    &::after
      content ""
      position absolute
      top 0
      right 0
      bottom 0
      width 1px
      background var(--sa-border)

    .top-new
      margin 16px

      :deep(.ant-btn)
        width 100%

    .list
      width 276px
      display flex
      flex-direction column
      gap 8px
      padding 0 14px
      height calc(100% - 68px)
      overflow-y auto

      .conversation
        position relative
        display flex
        align-items center
        gap 9px
        min-height 46px
        padding 11px 12px
        color var(--sa-text-secondary)
        background rgba(39, 59, 50, 0.5)
        border 1px solid transparent
        border-radius 10px
        cursor pointer
        transition background-color 0.2s ease, border-color 0.2s ease, transform 0.2s var(--sa-ease), color 0.2s ease

        :deep(.anticon)
          flex 0 0 auto
          color var(--sa-text-muted)
          transition color 0.2s ease

        &:hover
          color var(--sa-text)
          background rgba(48, 73, 60, 0.74)
          border-color var(--sa-border)
          transform translateX(2px)

          :deep(.anticon)
            color var(--sa-accent)

        &:first-child
          margin-top 6px

        &:last-child
          margin-bottom 10px

        .part-text
          flex 1
          overflow hidden
          white-space nowrap
          text-overflow ellipsis

        :deep(.ant-input)
          min-width 0

      .selected
        color var(--sa-accent-strong)
        background linear-gradient(100deg, rgba(61, 99, 80, 0.88), rgba(42, 68, 55, 0.82))
        border-color rgba(132, 241, 194, 0.3)
        box-shadow 0 0 18px rgba(76, 225, 164, 0.06) inset

        &::before
          content ""
          position absolute
          left -1px
          top 10px
          bottom 10px
          width 2px
          background var(--sa-accent)
          border-radius 2px
          box-shadow 0 0 10px rgba(132, 241, 194, 0.5)

  .chat-record
    position relative
    flex 1
    min-width 0
    display flex
    flex-direction column
    background linear-gradient(160deg, rgba(27, 43, 36, 0.64), rgba(20, 33, 27, 0.8))

    .toggle-container
      position absolute
      left 0
      top 50%
      width 26px
      height 26px
      transform translate(-50%, -50%)
      background rgba(40, 61, 51, 0.96)
      border 1px solid var(--sa-border)
      box-shadow 0 6px 18px rgba(0, 0, 0, 0.25)
      border-radius 50%
      cursor pointer
      z-index 1
      transition background-color 0.2s ease, border-color 0.2s ease, transform 0.2s var(--sa-ease)

      &:hover
        background rgba(52, 78, 65, 0.98)
        border-color var(--sa-border-strong)
        transform translate(-50%, -50%) scale(1.06)

      .toggle-btn
        display inline-block
        width 26px
        height 26px
        line-height 26px
        text-align center
        color var(--sa-accent)

    .chat-agent
      min-height 52px
      padding 9px 18px
      background rgba(33, 52, 43, 0.44)
      border-bottom 1px solid var(--sa-border)
      display flex
      gap 10px
      align-items center

      .agent-hint
        color var(--sa-text-muted)
        font-size 12px

    .no-message
      flex 1
      display flex
      flex-direction column
      justify-content center
      align-items center
      gap 16px
      padding 32px
      color var(--sa-text-secondary)
      font-size 18px
      text-align center
      letter-spacing 0.01em

      &::before
        content ""
        width 58px
        height 58px
        background radial-gradient(circle at 35% 30%, rgba(205, 255, 233, 0.88), rgba(120, 235, 183, 0.2) 36%, transparent 68%), rgba(65, 109, 87, 0.4)
        border 1px solid rgba(155, 247, 207, 0.28)
        border-radius 50%
        box-shadow 0 0 42px rgba(83, 232, 172, 0.16), 0 0 0 10px rgba(132, 241, 194, 0.025)
        animation welcome-pulse 3.2s ease-in-out infinite

    .chat-wrapper
      flex 1
      min-height 0
      overflow hidden

    .chat-ul
      padding 20px clamp(14px, 3vw, 40px) 0

    .chat-item
      animation message-in 0.3s var(--sa-ease) both

      &:hover .chat-right .chat-copy
        display block

      &:hover .chat-left .chat-copy
        display block

      .chat-right
        padding-bottom 34px
        display flex
        flex-direction row-reverse

        .chat-right-content
          position relative
          margin-right 10px
          min-width 0
          max-width calc(100% - 48px)

          .chat-right-time
            text-align right

          .chat-content
            padding 10px 14px
            border 1px solid rgba(159, 219, 192, 0.13)
            border-radius 14px 4px 14px 14px
            background rgba(54, 78, 67, 0.88)
            color var(--sa-text)
            font-size 14px
            box-shadow 0 10px 24px rgba(2, 9, 6, 0.12)

        .chat-copy
          display none
          position absolute
          left 0
          bottom -24px
          cursor pointer
          color var(--sa-text-muted)
          font-size 12px

          .copy
            margin-right 10px

      .chat-left
        padding-bottom 34px
        display flex

        .chat-left-content
          position relative
          margin-left 10px
          min-width 0
          flex 1

        .chat-copy
          display none
          position absolute
          right 0
          bottom -24px
          cursor pointer
          color var(--sa-text-muted)
          font-size 12px

          .copy
            margin-right 10px

      .chat-copy span
        padding 3px 7px
        border-radius 6px
        transition color 0.2s ease, background-color 0.2s ease

        &:hover
          color var(--sa-accent)
          background rgba(132, 241, 194, 0.07)

      .avatar
        display inline-flex
        align-items center
        justify-content center
        width 36px
        height 36px
        color #07130e
        background linear-gradient(145deg, #9bf6cf, #5ed7a6)
        border-radius 50%
        border 1px solid rgba(205, 255, 235, 0.34)
        box-shadow 0 0 20px rgba(94, 215, 166, 0.12)
        font-family "Cascadia Code", Consolas, monospace
        font-size 12px
        font-weight 700
        text-align center

      .my
        color #f8f3e9
        background linear-gradient(145deg, #c88c5d, #9e623e)
        border-color rgba(255, 210, 174, 0.28)

      .chat-time
        margin-bottom 6px
        color var(--sa-text-muted)
        font-size 11px

      .chat-marked
        padding 10px 14px
        border 1px solid rgba(159, 219, 192, 0.1)
        border-radius 4px 14px 14px 14px
        font-size 14px
        background rgba(34, 52, 43, 0.86)
        box-shadow 0 10px 24px rgba(2, 9, 6, 0.1)

    .chat-bottom
      display flex
      align-items center
      padding 13px 0 15px
      background rgba(24, 39, 32, 0.66)
      border-top 1px solid var(--sa-border)
      backdrop-filter blur(18px)

      .chat-input
        flex 1
        margin 0 14px

        :deep(.ant-input)
          min-height 44px
          padding-top 10px
          padding-bottom 10px

      .chat-send
        margin-right 14px
        display flex
        align-items center

        :deep(.ant-btn)
          min-width 86px

@media (max-width: 900px)
  .chat-container
    .chat-list
      flex-basis 240px
      width 240px

      .list
        width 240px

@media (max-width: 680px)
  .chat-container
    inset 10px
    border-radius 14px

    .chat-list
      flex-basis 210px
      width 210px

      .list
        width 210px
        padding 0 10px

      .top-new
        margin 10px

    .chat-record
      .chat-agent
        padding 8px 12px

        .agent-hint
          display none

      .chat-ul
        padding 14px 12px 0

      .chat-bottom
        .chat-send :deep(.ant-btn)
          min-width 44px
          padding-inline 12px

          span:not(.anticon)
            display none

@keyframes message-in
  from
    opacity 0
    transform translateY(6px)
  to
    opacity 1
    transform translateY(0)

@keyframes welcome-pulse
  0%,
  100%
    transform scale(0.98)
    opacity 0.82
  50%
    transform scale(1.04)
    opacity 1
</style>
