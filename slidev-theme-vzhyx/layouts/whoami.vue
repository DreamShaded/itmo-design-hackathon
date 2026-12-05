<script setup>
import { useNav } from '@slidev/client'
import { computed } from 'vue'

const nav = useNav()
const showNumber = computed(() => nav.currentPage.value > 1)
</script>

<template>
  <div class="slidev-layout whoami-layout">
    <div class="whoami-layout__text">
      <slot />
    </div>
    <div class="whoami-layout__media">
      <slot name="media" />
    </div>
    <div v-if="showNumber" class="slide-number">
      {{ nav.currentPage.value }}
    </div>
  </div>
</template>

<style scoped>
/* Двухколоночный слайд: текст слева тянется до небольшого отступа перед фото,
   медиа справа — панель во всю высоту слайда с фиксированной пропорцией. */
.whoami-layout {
  display: flex;
  align-items: stretch;
  gap: 2.5rem;
  height: 100%;
}

.whoami-layout__text {
  flex: 1 1 auto;
  min-width: 0;
}

/* Отступ от заголовка слайда к контенту — крупнее, чем глобальные 0.4rem. */
.whoami-layout__text :deep(h2) {
  margin-bottom: 1.5rem;
}

/* Высота = вся доступная высота слайда, ширина следует из пропорции (портрет 3:4).
   Так фото рендерится «по высоте», а не «по ширине». */
.whoami-layout__media {
  flex: 0 0 auto;
  align-self: stretch;
  aspect-ratio: 3 / 4;
  min-height: 0;
}
</style>
