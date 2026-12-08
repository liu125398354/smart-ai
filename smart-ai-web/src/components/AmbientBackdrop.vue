<template>
  <div class="ambient-backdrop" :class="`ambient-backdrop--${variant}`" aria-hidden="true">
    <span class="ambient-glow ambient-glow--mint"></span>
    <span class="ambient-glow ambient-glow--warm"></span>
    <span class="ambient-grid"></span>
    <span class="ambient-orbit ambient-orbit--outer"></span>
    <span class="ambient-orbit ambient-orbit--inner"></span>
    <span class="ambient-scan"></span>
    <span class="ambient-noise"></span>
  </div>
</template>

<script setup>
defineProps({
  variant: {
    type: String,
    default: 'workspace'
  }
})
</script>

<style scoped lang="stylus">
.ambient-backdrop
  position absolute
  inset 0
  z-index 0
  overflow hidden
  pointer-events none
  background radial-gradient(circle at 50% 42%, rgba(102, 151, 130, 0.2), transparent 48%), linear-gradient(145deg, #1b2b24, #17251f 58%, #1a2922)

  &::after
    content ""
    position absolute
    inset 0
    background radial-gradient(circle at center, transparent 30%, rgba(10, 18, 14, 0.24) 100%)

  .ambient-glow
    position absolute
    border-radius 50%
    filter blur(88px)
    opacity 0.34
    animation ambient-glow 10s ease-in-out infinite alternate

    &--mint
      left -14vw
      bottom -25vw
      width 50vw
      height 50vw
      background rgba(61, 232, 168, 0.34)

    &--warm
      top -24vw
      right -12vw
      width 40vw
      height 40vw
      background rgba(229, 155, 81, 0.24)
      animation-delay -4s

  .ambient-grid
    position absolute
    left -28%
    bottom -44%
    width 156%
    height 88%
    opacity 0.56
    background-image linear-gradient(rgba(130, 240, 195, 0.1) 1px, transparent 1px), linear-gradient(90deg, rgba(130, 240, 195, 0.1) 1px, transparent 1px)
    background-size 56px 56px
    transform perspective(620px) rotateX(66deg)
    transform-origin 50% 100%
    mask-image linear-gradient(to top, #000, transparent 84%)
    -webkit-mask-image linear-gradient(to top, #000, transparent 84%)
    animation ambient-grid-flow 12s linear infinite

  .ambient-orbit
    position absolute
    aspect-ratio 1
    border 1px solid rgba(136, 246, 201, 0.07)
    border-radius 50%

    &::before
      content ""
      position absolute
      inset -1px
      border-radius 50%
      background conic-gradient(from 110deg, transparent 0 68%, rgba(135, 255, 207, 0.46) 74%, transparent 81%)
      mask radial-gradient(farthest-side, transparent calc(100% - 2px), #000 calc(100% - 1px))
      -webkit-mask radial-gradient(farthest-side, transparent calc(100% - 2px), #000 calc(100% - 1px))
      animation ambient-orbit 30s linear infinite

    &--outer
      top -34vw
      right -20vw
      width 68vw

    &--inner
      left -22vw
      bottom -44vw
      width 76vw
      border-color rgba(255, 186, 101, 0.06)

      &::before
        background conic-gradient(from 220deg, transparent 0 74%, rgba(255, 188, 104, 0.3) 80%, transparent 85%)
        animation-direction reverse
        animation-duration 38s

  .ambient-scan
    position absolute
    top -28%
    left 0
    width 100%
    height 26%
    opacity 0.5
    background linear-gradient(to bottom, transparent, rgba(112, 242, 190, 0.08) 50%, transparent)
    filter blur(1px)
    animation ambient-scan 14s cubic-bezier(0.45, 0, 0.55, 1) infinite

  .ambient-noise
    position absolute
    inset 0
    opacity 0.1
    background-image radial-gradient(rgba(221, 255, 242, 0.48) 0.5px, transparent 0.7px)
    background-size 5px 5px
    mix-blend-mode soft-light

.ambient-backdrop--error
  background radial-gradient(circle at 48% 38%, rgba(112, 160, 137, 0.24), transparent 52%), linear-gradient(145deg, #1c2c25, #17251f 64%, #1a2922)

  .ambient-glow--mint
    left 18%
    bottom -34%
    width 66%
    height 66%

  .ambient-glow--warm
    top -30%
    right 2%
    width 50%
    height 50%

  .ambient-orbit--outer
    top 50%
    right -20%
    width 56vw
    transform translateY(-50%)

@keyframes ambient-glow
  from
    opacity 0.24
    transform scale(0.96)
  to
    opacity 0.42
    transform scale(1.06)

@keyframes ambient-grid-flow
  from
    background-position 0 0, 0 0
  to
    background-position 0 56px, 56px 0

@keyframes ambient-orbit
  to
    transform rotate(360deg)

@keyframes ambient-scan
  0%
    transform translateY(0)
    opacity 0
  14%
    opacity 0.6
  78%
    opacity 0.3
  100%
    transform translateY(510%)
    opacity 0

@media (max-width: 720px)
  .ambient-glow--mint
    left -52vw
    bottom -12vw
    width 100vw
    height 100vw

  .ambient-glow--warm
    top -20vw
    right -42vw
    width 88vw
    height 88vw

  .ambient-grid
    left -72%
    bottom -30%
    width 244%
    height 62%

  .ambient-orbit--outer
    top -36vw
    right -44vw
    width 128vw

  .ambient-orbit--inner
    left -68vw
    bottom -82vw
    width 164vw

@media (prefers-reduced-motion: reduce)
  .ambient-glow,
  .ambient-grid,
  .ambient-orbit::before,
  .ambient-scan
    animation none
</style>
