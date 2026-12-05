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

// Slidev дописывает base (на Pages это /itmo-design-hackathon/) только к
// <img> прямо в markdown, а пропсы компонента уходят в DOM как есть.
// Поэтому корневые пути из public/ резолвим сами; внешние URL не трогаем.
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
  border: 2px solid var(--cp-cyan);
  box-shadow: 0 0 0 4px rgba(0, 240, 255, 0.08), 0 14px 30px rgba(0, 0, 0, 0.6);
  opacity: 0;
  transform: translateY(24px) scale(0.92) rotate(var(--rot));
  transition:
    opacity 0.35s ease-out,
    transform 0.35s cubic-bezier(0.2, 0.9, 0.3, 1.3);
}
.stack-item.shown {
  opacity: 1;
  transform: rotate(var(--rot));
}
/* каждая следующая фотка налезает на предыдущую примерно на треть */
.stack-item:nth-child(1) { left: 0; top: 18px; --rot: -6deg; }
.stack-item:nth-child(2) { left: 172px; top: 0; --rot: 4deg; border-color: var(--cp-magenta); }
.stack-item:nth-child(3) { left: 344px; top: 26px; --rot: -3deg; border-color: var(--cp-yellow); }
.stack-item:nth-child(4) { left: 516px; top: 6px; --rot: 7deg; }

@media (prefers-reduced-motion: reduce) {
  .stack-item {
    transition: opacity 0.2s linear;
    transform: rotate(var(--rot));
  }
}
</style>
