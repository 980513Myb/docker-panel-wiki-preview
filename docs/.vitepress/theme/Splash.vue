<script setup lang="ts">
import { onMounted, ref } from 'vue'

const show = ref(true)
const leaving = ref(false)

function enter() {
  leaving.value = true
  setTimeout(() => { show.value = false }, 650)
}

onMounted(() => {
  document.body.style.overflow = 'hidden'
})

function onLeave() {
  document.body.style.overflow = ''
}
</script>

<template>
  <div v-if="show" class="dp-splash" :class="{ leaving }" @after-leave="onLeave">
    <div class="dp-splash-glow glow-a"></div>
    <div class="dp-splash-glow glow-b"></div>
    <div class="dp-splash-glow glow-c"></div>
    <div class="dp-splash-grid"></div>
    <button class="dp-splash-skip" @click="enter">跳过</button>
    <div class="dp-splash-inner">
      <p class="dp-splash-line line-1">容器一多，地址记不住、面板乱成一团？</p>
      <h1 class="dp-splash-title line-2">一个面板，<span>全部搞定</span></h1>
      <div class="dp-splash-features">
        <div class="dp-splash-card card-1">
          <strong>多节点，一处管</strong>
          <small>NAS、VPS、云服务器，一个面板全管</small>
        </div>
        <div class="dp-splash-card card-2">
          <strong>容器自动上墙</strong>
          <small>自动获取端口、填好内外网地址、匹配图标，不用手动录</small>
        </div>
        <div class="dp-splash-card card-3">
          <strong>浏览器里开终端</strong>
          <small>SSH 直接连，手机上也能救急</small>
        </div>
        <div class="dp-splash-card card-4">
          <strong>一条龙</strong>
          <small>导航、Compose、监控、通知，一个面板全包</small>
        </div>
      </div>
      <div class="dp-splash-brand line-3">
        <div class="dp-splash-logo">DP</div>
        <div class="dp-splash-name">Docker-Panel</div>
      </div>
      <button class="dp-splash-enter line-4" @click="enter">点击进入</button>
    </div>
  </div>
</template>
