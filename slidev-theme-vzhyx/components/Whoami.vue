<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from 'vue'

const props = withDefaults(defineProps<{
  images?: string[]
  interval?: number
}>(), {
  images: () => [
    '/images/whoami/1.jpg',
    '/images/whoami/2.jpg',
    '/images/whoami/3.jpg',
  ],
  interval: 5000,
})

const current = ref(0)
let timer: ReturnType<typeof setInterval> | undefined

onMounted(() => {
  if (props.images.length <= 1) return
  timer = setInterval(() => {
    current.value = (current.value + 1) % props.images.length
  }, props.interval)
})

onBeforeUnmount(() => {
  if (timer) clearInterval(timer)
})
</script>

<template>
  <div class="whoami">
    <img
      v-for="(src, i) in images"
      :key="src"
      :src="src"
      alt=""
      class="whoami__img"
      :class="{ 'is-active': i === current }"
    />
  </div>
</template>

<style scoped>
.whoami {
  position: relative;
  width: 100%;
  height: 100%;
  min-height: 0;
  border-radius: var(--radius-lg, 14px);
  overflow: hidden;
}

.whoami__img {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  opacity: 0;
  transition: opacity 0.8s ease;
}

.whoami__img.is-active {
  opacity: 1;
}
</style>
