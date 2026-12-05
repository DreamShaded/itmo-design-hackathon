<script setup lang="ts">
// Фото-экспонат: под кадром лежит его же размытая копия, и цвет кадра
// «проливается» на тёмный фон, как свет от экрана. Без подписи.
// fill — растянуть на всю область контента (родитель позиционирован).
import { computed } from "vue";

const props = defineProps({
	src: { type: String, required: true },
	alt: { type: String, required: true },
	fill: { type: Boolean, default: false },
	// object-position, если важную часть кадра нужно удержать при обрезке
	position: { type: String, default: "50% 50%" },
});

// Slidev дописывает base (на Pages — /itmo-design-hackathon/v2/) только к
// <img> прямо в markdown, а пропсы компонента уходят в DOM как есть.
// Поэтому корневые пути из public/ резолвим сами; внешние URL не трогаем.
const BASE = import.meta.env.BASE_URL;
const url = computed(() => {
	if (/^(?:[a-z]+:)?\/\//i.test(props.src) || props.src.startsWith("data:")) return props.src;
	return `${BASE.replace(/\/$/, "")}/${props.src.replace(/^\//, "")}`;
});
</script>

<template>
  <figure class="exhibit" :class="{ fill: props.fill }">
    <img class="aura" :src="url" alt="" aria-hidden="true" :style="{ objectPosition: props.position }">
    <img class="shot" :src="url" :alt="props.alt" :style="{ objectPosition: props.position }">
  </figure>
</template>

<style scoped>
.exhibit {
  position: relative;
  width: fit-content;
  max-width: 100%;
  margin: 0 auto;
}
.aura {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;
  filter: blur(42px) saturate(1.6);
  opacity: 0.55;
  transform: scale(1.04);
}
.shot {
  position: relative;
  display: block;
  max-width: 100%;
  max-height: 430px;
  border-radius: 1.25rem;
  box-shadow: 0 0 0 1px rgba(232, 246, 255, 0.08);
}
.exhibit.fill {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  margin: 0;
}
.exhibit.fill .shot {
  width: 100%;
  height: 100%;
  max-height: none;
  object-fit: cover;
}
</style>
