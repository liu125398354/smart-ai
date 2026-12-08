<template>
  <div class="markdown-body-custom">
    <Viewer :value="safeContent" :plugins="plugins" />
  </div>
</template>

<script setup>
import { computed } from 'vue'
import { Viewer } from '@bytemd/vue-next'

// 插件
import gfm from '@bytemd/plugin-gfm'
import highlight from '@bytemd/plugin-highlight'
import math from '@bytemd/plugin-math'
import mermaid from '@bytemd/plugin-mermaid'
import breaks from '@bytemd/plugin-breaks'
import frontmatter from '@bytemd/plugin-frontmatter'

// 样式
import 'bytemd/dist/index.css'
import 'katex/dist/katex.min.css'
import 'highlight.js/styles/atom-one-dark.css'

// ✅ 让 highlight.js 认识 mermaid，避免警告
import hljs from 'highlight.js'
hljs.registerLanguage('mermaid', function () {
  return { name: 'mermaid', contains: [] }
})

// props
let props = defineProps({
  content: {
    type: String,
    required: true
  }
})

// 插件
const plugins = [gfm(), highlight(), math(), mermaid(), breaks(), frontmatter()]

/* 计算属性 */
const safeContent = computed(() => {
  // 块级 \[…\] → $$...$$
  // 行内 \(...\) → $...$
  return (
    props.content
      // 块级公式 \[...\] → $$...$$
      .replace(/\\\[(.*?)\\\]/gs, (_, expr) => `$$${expr}$$`)
      // 行内公式 \(...\) → $...$
      .replace(/\\\((.*?)\\\)/gs, (_, expr) => `$${expr}$`)
  )
})
</script>

<style scoped lang="stylus">
.markdown-body-custom
  color var(--sa-text)
  font-family "Bahnschrift", "Avenir Next", "PingFang SC", "Microsoft YaHei", sans-serif
  font-size 15px
  line-height 1.7
  padding 1rem 1.2rem
  overflow-x hidden

:deep(p)
  margin 0.55em 0

:deep(a)
  color var(--sa-accent)

  &:hover
    color var(--sa-accent-strong)

:deep(h1)
  font-size 1.9em
  margin 1em 0 0.6em
  font-weight 700
  color #f2faf6
  border-bottom 1px solid var(--sa-border)
  padding-bottom 0.3em

:deep(h2)
  font-size 1.5em
  margin 1em 0 0.5em
  font-weight 600
  color #f2faf6
  border-bottom 1px solid var(--sa-border)
  padding-bottom 0.2em

:deep(h3)
  font-size 1.2em
  margin 0.8em 0 0.4em
  font-weight 600
  color #e0f4ea

:deep(ul), :deep(ol)
  padding-left 1.5rem

:deep(li::marker)
  color rgba(132, 241, 194, 0.64)

:deep(table)
  border-collapse collapse
  margin 1em 0
  width 100%
  overflow hidden
  border 1px solid var(--sa-border)
  border-radius 10px

:deep(th), :deep(td)
  border 1px solid var(--sa-border)
  padding 0.5em 0.7em

:deep(th)
  color var(--sa-text-secondary)
  background rgba(48, 72, 60, 0.82)
  font-weight 600

:deep(pre)
  background #14221c
  color #dcece5
  border-radius 10px
  padding 0.75em 1em
  overflow-x auto
  font-size 0.9em
  border 1px solid var(--sa-border)
  box-shadow 0 10px 26px rgba(0, 0, 0, 0.12)

:deep(code)
  font-family "Cascadia Code", Consolas, monospace
  color #b9f4d9
  background rgba(132, 241, 194, 0.07)
  border-radius 5px
  padding 0.15em 0.3em

:deep(pre code)
  background transparent
  color inherit

:deep(.mermaid)
  background transparent
  margin 1.2em 0
  text-align center
  overflow-x auto

:deep(.katex-display)
  overflow-x auto
  padding 0.5em 0
  text-align center

:deep(blockquote)
  border-left 3px solid rgba(132, 241, 194, 0.46)
  padding-left 1em
  color var(--sa-text-secondary)
  background rgba(132, 241, 194, 0.045)
  margin 0.8em 0
  border-radius 0 8px 8px 0

:deep(hr)
  border 0
  border-top 1px solid var(--sa-border)
  margin 1.4em 0

:deep(.bytemd)
  background transparent
  color inherit

:deep(.markdown-body)
  color inherit !important
  background transparent !important

:deep(.bytemd-mermaid)
  display flex
  justify-content center
  background rgba(19, 33, 27, 0.74)
  border 1px solid var(--sa-border)
  border-radius 10px
  padding 0.75rem
  overflow-x auto

:deep(.bytemd-mermaid svg)
  max-width 100%
  height auto
</style>
