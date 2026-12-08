<template>
  <div class="markdown-body" v-html="safeContent" />
</template>

<script setup>
import { computed } from 'vue'

import 'github-markdown-css/github-markdown.css'
import hljs from 'highlight.js'
import 'highlight.js/styles/atom-one-dark.css'
// import 'highlight.js/styles/github.css'

import MarkdownIt from 'markdown-it'
import 'katex/dist/katex.min.css'

import DOMPurify from 'dompurify'

/* 定义属性 */
let props = defineProps({
  content: {
    type: String,
    required: true
  }
})

// 创建 markdown-it 实例并配置 KaTeX 插件
const md = new MarkdownIt({
  html: true, // 允许 HTML 标签
  linkify: true, // 自动转换 URL 为链接
  typographer: true, // 优化排版
  highlight: (str, lang) => {
    if (lang && hljs.getLanguage(lang)) {
      try {
        return (
          '<pre class="hljs"><code>' +
          hljs.highlight(str, { language: lang }).value +
          '</code></pre>'
        )
      } catch (err) {
        return '<pre class="hljs"><code>' + md.utils.escapeHtml(str) + '</code></pre>'
      }
    }
    return '<pre class="hljs"><code>' + md.utils.escapeHtml(str) + '</code></pre>'
  }
})

// 块级公式 \[...\] → $$...$$
// 行内 \(...\) → $...$
const safeContent = computed(() => {
  let processedContent = props.content
    // 块级公式 \[...\] → $$...$$
    .replace(/\\\[(.*?)\\\]/gs, (_, expr) => `$$${expr}$$`)
    // 行内公式 \(...\) → $...$
    .replace(/\\\((.*?)\\\)/gs, (_, expr) => `$${expr}$`)

  const html = md.render(processedContent)
  return DOMPurify.sanitize(html)
})
</script>

<style scoped lang="stylus">
.markdown-body
  color var(--sa-text)
  background transparent !important
  font-family "Bahnschrift", "Avenir Next", "PingFang SC", "Microsoft YaHei", sans-serif
  font-size 15px
  line-height 1.72
  padding 1rem 1.2rem

  :deep(a)
    color var(--sa-accent)

  :deep(h1),
  :deep(h2)
    color #f2faf6
    border-bottom-color var(--sa-border)

  :deep(code)
    color #b9f4d9
    background rgba(132, 241, 194, 0.07)

  :deep(pre)
    color #dcece5
    background #14221c
    border 1px solid var(--sa-border)
    border-radius 10px

  :deep(blockquote)
    color var(--sa-text-secondary)
    background rgba(132, 241, 194, 0.045)
    border-left-color rgba(132, 241, 194, 0.46)

  :deep(table)
    border 1px solid var(--sa-border)

  :deep(th),
  :deep(td)
    border-color var(--sa-border)

  :deep(th)
    color var(--sa-text-secondary)
    background rgba(48, 72, 60, 0.82)

:deep(.katex-display)
  overflow-x: auto
  overflow-y: hidden
  padding 0.5rem 0
</style>
