<script setup lang="ts">
// Стопка фото, которые появляются по одной раз в interval мс и частично
// налезают друг на друга. Таймер живёт только пока слайд активен:
// Slidev держит инстанс слайда смонтированным и вне показа, поэтому
// onMounted не годится — слушаем useIsSlideActive.
// Вне обычного показа (обзор, презентер, превью следующего слайда,
// экспорт) стопка показана целиком, чтобы миниатюры не были пустыми.
import { computed, onBeforeUnmount, ref, watch } from "vue";
import { useIsSlideActive, useSlideContext } from "@slidev/client";

interface Photo {
	src: string;
	alt: string;
	// подсказка при наведении, сюда кладём атрибуцию CC BY
	title?: string;
}

const props = defineProps({
	photos: { type: Array as () => Photo[], required: true },
	interval: { type: Number, default: 1000 },
});

// Slidev дописывает base только к <img> прямо в markdown, а пропсы
// компонента уходят в DOM как есть — корневые пути резолвим сами.
const BASE = import.meta.env.BASE_URL;
function withBase(src: string): string {
	if (/^(?:[a-z]+:)?\/\//i.test(src) || src.startsWith("data:")) return src;
	return `${BASE.replace(/\/$/, "")}/${src.replace(/^\//, "")}`;
}

const isActive = useIsSlideActive();
const { $renderContext } = useSlideContext();

const revealed = ref(0);
let timer: ReturnType<typeof setInterval> | undefined;

function stop() {
	if (timer !== undefined) {
		clearInterval(timer);
		timer = undefined;
	}
}

function start() {
	stop();
	// первое фото — сразу при входе, дальше по одному на тик
	revealed.value = Math.min(1, props.photos.length);
	if (revealed.value >= props.photos.length) return;
	timer = setInterval(() => {
		revealed.value += 1;
		if (revealed.value >= props.photos.length) stop();
	}, Math.max(100, props.interval));
}

const animated = computed(() => $renderContext.value === "slide");

watch(
	[isActive, animated],
	([active, anim]) => {
		if (!anim) {
			stop();
			revealed.value = props.photos.length;
		} else if (active) {
			start();
		} else {
			stop();
			revealed.value = 0;
		}
	},
	{ immediate: true },
);

onBeforeUnmount(stop);
</script>

<template>
  <div class="photo-stack">
    <img
      v-for="(photo, i) in props.photos"
      :key="photo.src"
      :src="withBase(photo.src)"
      :alt="photo.alt"
      :title="photo.title"
      class="stack-item"
      :class="{ shown: i < revealed }"
      :style="{ zIndex: i + 1 }"
    >
  </div>
</template>

<style scoped>
.photo-stack {
  position: relative;
  width: 760px;
  max-width: 100%;
  height: 340px;
  margin: 0 auto;
}
.stack-item {
  position: absolute;
  width: 232px;
  height: 310px;
  object-fit: cover;
  border-radius: 1.125rem;
  /* у каждой фотки своё цветное свечение из палитры */
  box-shadow:
    0 0 0 1px rgba(232, 246, 255, 0.12),
    0 0 48px -6px var(--glow),
    0 24px 40px rgba(0, 0, 0, 0.55);
  opacity: 0;
  filter: blur(6px);
  transform: translateY(28px) scale(0.94) rotate(var(--rot));
  transition:
    opacity 0.5s var(--mu-ease),
    filter 0.5s var(--mu-ease),
    transform 0.6s var(--mu-ease);
}
.stack-item.shown {
  opacity: 1;
  filter: none;
  transform: rotate(var(--rot));
}
/* каждая следующая фотка налезает на предыдущую примерно на треть */
.stack-item:nth-child(1) { left: 0; top: 18px; --rot: -5deg; --glow: rgba(0, 240, 255, 0.45); }
.stack-item:nth-child(2) { left: 172px; top: 0; --rot: 3deg; --glow: rgba(255, 42, 109, 0.45); }
.stack-item:nth-child(3) { left: 344px; top: 26px; --rot: -2deg; --glow: rgba(249, 240, 2, 0.4); }
.stack-item:nth-child(4) { left: 516px; top: 6px; --rot: 6deg; --glow: rgba(157, 77, 255, 0.5); }

@media (prefers-reduced-motion: reduce) {
  .stack-item {
    filter: none;
    transition: opacity 0.2s linear;
    transform: rotate(var(--rot));
  }
}
</style>
