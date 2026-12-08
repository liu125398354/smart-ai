<template>
  <div class="drawing-wrapper">
    <div class="drawing-left">
      <a-form ref="formRef" :model="formState" :rules="rules">
        <div class="prompt">提示词</div>
        <a-form-item name="prompt">
          <a-textarea
            v-model:value="formState.prompt"
            :rows="4"
            placeholder="请输入提示词，提示词越准确，画图越清晰"
            show-count
            :maxlength="300"
          />
        </a-form-item>
        <div class="prompt">反向提示词</div>
        <a-form-item name="negativePrompt">
          <a-textarea
            v-model:value="formState.negativePrompt"
            :rows="4"
            placeholder="反向提示词"
            show-count
            :maxlength="300"
          />
        </a-form-item>
        <a-form-item label="图片分辨率">
          <a-input-number
            v-model:value="formState.width"
            class="number"
            addon-before="宽"
            min="64"
            max="2048"
            @blur="widthBlur"
          />
          <a-input-number
            v-model:value="formState.height"
            class="number"
            addon-before="高"
            min="64"
            max="2048"
            @blur="heightBlur"
          />
        </a-form-item>
        <a-form-item label="数量">
          <a-slider
            v-model:value="formState.batch_size"
            :marks="marks"
            :step="null"
            :min="1"
            :max="4"
          >
            <template #mark="{ label, point }">
              <template v-if="point === 100">
                <strong>{{ label }}</strong>
              </template>
              <template v-else>
                {{ label }}
              </template>
            </template>
          </a-slider>
        </a-form-item>
      </a-form>
      <div class="generated" @click="makePicture">生成图片</div>
    </div>
    <div class="drawing-right">
      <div v-if="visible" class="progress">
        <a-progress
          :percent="progress"
          :stroke-color="{
            from: '#78e9b8',
            to: '#f0b36f'
          }"
          status="active"
          :stroke-width="15"
          :show-info="false"
        />
        <div>正在生成图片中... {{ progress }}%</div>
      </div>
      <div class="img-wrapper">
        <div v-for="(item, index) in images.length > 0 ? images : currentImage" :key="index">
          <a-image :src="'data:image/png;base64,' + item" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import { v4 as uuidv4 } from 'uuid'
import drawingApic from '@/api/drawing'

const formRef = ref()
const formState = reactive({
  prompt: '',
  negativePrompt: '',
  width: 512,
  height: 512,
  batch_size: 1
})
const rules = ref({
  prompt: [{ required: true, message: '请输入提示词', trigger: 'blur' }]
})

const marks = ref({
  1: '1',
  2: '2',
  3: '3',
  4: '4'
})

const images = ref([])
const currentImage = ref([])
const progress = ref(0)
const task_id = ref('')
const visible = ref(false)
const currentInterval = ref(null)

function widthBlur() {
  if (!formState.width) {
    formState.width = 512
  }
}

function heightBlur() {
  if (!formState.height) {
    formState.height = 512
  }
}

function makePicture() {
  formRef.value
    .validate()
    .then(() => {
      task_id.value = uuidv4()
      let params = { ...formState, ...{ task_id: task_id.value } }
      drawingApic.makePic(params).then((res) => {
        images.value = res.message.images
        clearInterval(currentInterval.value)
        currentInterval.value = null
      })
      currentInterval.value = setInterval(() => {
        drawingApic
          .getProgress({
            task_id: task_id.value
          })
          .then((res) => {
            progress.value = res.message.progress
            if (res.message.currentImage) {
              currentImage.value = []
              currentImage.value.push(res.message.currentImage)
            }
          })
      }, 1500)
    })
    .catch((error) => {
      console.log('error', error)
    })
}
</script>

<style scoped lang="stylus">
.drawing-wrapper
  position absolute
  inset 16px
  overflow hidden
  display flex
  background rgba(23, 38, 31, 0.78)
  border 1px solid var(--sa-border)
  border-radius var(--sa-radius-lg)
  box-shadow var(--sa-shadow)
  backdrop-filter blur(22px) saturate(1.12)

  .drawing-left
    flex 0 0 clamp(300px, 31vw, 390px)
    min-width 0
    padding 24px
    overflow-y auto
    background rgba(28, 45, 37, 0.8)
    border-right 1px solid var(--sa-border)

    :deep(.ant-form-item)
      margin-bottom 18px

    :deep(.ant-form-item-label)
      padding-bottom 7px

    :deep(.ant-input)
      padding 10px 12px
      resize none

    .prompt
      position relative
      margin 2px 0 8px
      padding-left 12px
      color var(--sa-text-secondary)
      font-size 12px
      font-weight 600
      letter-spacing 0.08em

      &::before
        content ""
        position absolute
        left 0
        top 4px
        bottom 4px
        width 2px
        background linear-gradient(var(--sa-accent), rgba(132, 241, 194, 0.12))
        border-radius 2px

    .number
      margin-bottom 10px
      margin-right 10px
      width 122px

    .generated
      width 100%
      height 46px
      margin-top 8px
      text-align center
      color #06130d
      font-size 14px
      font-weight 700
      line-height 46px
      letter-spacing 0.1em
      background linear-gradient(105deg, #7ee9bb, #b8f6d6)
      border 1px solid rgba(205, 255, 235, 0.22)
      border-radius 10px
      box-shadow 0 0 26px rgba(90, 233, 173, 0.12)
      cursor pointer
      user-select none
      transition transform 0.2s var(--sa-ease), box-shadow 0.2s ease, filter 0.2s ease

      &:hover
        box-shadow 0 0 34px rgba(102, 240, 182, 0.22)
        filter brightness(1.05)
        transform translateY(-1px)

      &:active
        transform translateY(1px)

  .drawing-right
    position relative
    flex 1
    min-width 0
    display flex
    flex-direction column
    padding 18px
    background linear-gradient(160deg, rgba(27, 43, 36, 0.62), rgba(19, 32, 26, 0.8))

    &::after
      content ""
      position absolute
      inset 0
      pointer-events none
      background radial-gradient(circle at 50% 45%, rgba(103, 160, 134, 0.8) 0.6px, transparent 0.8px)
      background-size 24px 24px
      opacity 0.12

    .progress
      position relative
      z-index 1
      margin 0 auto 8px
      padding 14px 18px
      color var(--sa-text-secondary)
      text-align center
      font-size 13px
      background rgba(38, 58, 49, 0.72)
      border 1px solid var(--sa-border)
      border-radius 12px
      box-shadow 0 12px 30px rgba(0, 0, 0, 0.14)

      :deep(.ant-progress)
        min-width 280px

    .img-wrapper
      position relative
      z-index 1
      flex 1
      min-height 0
      display grid
      grid-template-columns repeat(auto-fit, minmax(180px, 1fr))
      gap 16px
      align-content center
      padding 18px
      overflow auto

      &:empty
        display flex
        align-items center
        justify-content center

        &::before
          content "等待灵感落笔 / GENERATION OUTPUT"
          padding 28px 32px
          color rgba(162, 201, 184, 0.46)
          font-family "Cascadia Code", Consolas, monospace
          font-size 11px
          letter-spacing 0.13em
          text-align center
          border 1px dashed rgba(165, 217, 194, 0.16)
          border-radius 14px
          background rgba(38, 58, 49, 0.25)

      > div
        display flex
        align-items center
        justify-content center
        min-width 0

      :deep(.ant-image)
        width 100%

      :deep(.ant-image-img)
        width 100%
        max-height calc(100dvh - 210px)
        object-fit contain
        border 1px solid var(--sa-border)
        border-radius 14px
        box-shadow 0 18px 44px rgba(0, 0, 0, 0.22)
        transition transform 0.28s var(--sa-ease), box-shadow 0.28s ease

        &:hover
          transform translateY(-3px)
          box-shadow 0 24px 54px rgba(0, 0, 0, 0.3)

@media (max-width: 760px)
  .drawing-wrapper
    inset 10px
    flex-direction column
    border-radius 14px

    .drawing-left
      flex 0 0 auto
      max-height 48%
      padding 16px
      border-right 0
      border-bottom 1px solid var(--sa-border)

    .drawing-right
      padding 12px

      .progress
        width 100%

        :deep(.ant-progress)
          min-width 0

      .img-wrapper
        grid-template-columns repeat(auto-fit, minmax(130px, 1fr))
        padding 12px
</style>
