<template>
  <a-config-provider :theme="appTheme">
    <router-view v-slot="{ Component }">
      <transition name="route-fade" mode="out-in">
        <component :is="Component" />
      </transition>
    </router-view>
  </a-config-provider>
</template>

<script setup>
import { theme } from 'ant-design-vue'

const appTheme = {
  algorithm: theme.darkAlgorithm,
  token: {
    colorPrimary: '#84f1c2',
    colorInfo: '#84f1c2',
    colorSuccess: '#84f1c2',
    colorWarning: '#f0b36f',
    colorError: '#ff8b8b',
    colorBgBase: '#1a2922',
    colorBgContainer: '#24382f',
    colorBgElevated: '#2b4036',
    colorText: '#edf8f3',
    colorTextSecondary: '#aac2b7',
    colorBorder: 'rgba(165, 217, 194, 0.18)',
    colorBorderSecondary: 'rgba(165, 217, 194, 0.12)',
    colorSplit: 'rgba(165, 217, 194, 0.1)',
    borderRadius: 10,
    controlHeight: 40,
    fontFamily: '"Bahnschrift", "Avenir Next", "PingFang SC", "Microsoft YaHei", sans-serif',
    motionDurationMid: '0.22s',
    motionDurationSlow: '0.32s',
    motionEaseInOut: 'cubic-bezier(0.22, 1, 0.36, 1)'
  },
  components: {
    Button: {
      borderRadius: 10,
      controlHeight: 38,
      primaryShadow: '0 0 24px rgba(102, 240, 182, 0.14)',
      defaultBg: '#263a31',
      defaultBorderColor: 'rgba(165, 217, 194, 0.18)',
      defaultColor: '#dcece5'
    },
    Input: {
      colorBgContainer: '#21332b',
      activeBorderColor: '#84f1c2',
      hoverBorderColor: 'rgba(139, 235, 192, 0.32)'
    },
    Select: {
      colorBgContainer: '#21332b',
      optionSelectedBg: 'rgba(132, 241, 194, 0.1)'
    },
    Modal: {
      contentBg: '#24382f',
      headerBg: '#24382f'
    },
    Table: {
      headerBg: '#2b4036',
      rowHoverBg: 'rgba(132, 241, 194, 0.055)',
      borderColor: 'rgba(165, 217, 194, 0.14)'
    },
    Menu: {
      itemBg: 'transparent',
      itemColor: '#aac2b7',
      itemHoverColor: '#b7f8d8',
      itemSelectedColor: '#b7f8d8'
    }
  }
}
</script>
