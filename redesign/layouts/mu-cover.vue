<script setup lang="ts">
// Титул: живая линза по центру, название поверх неё, внизу событие и команда.
// Вход — одна срежиссированная сцена: линза прорисовывается, слова названия
// поднимаются (SplitText в самом слайде), затем подзаголовок и низ.
// Фронтматтер (headmatter колоды или самого слайда):
//   event — название события, date — дата, tags — строка или массив
import { computed, nextTick, ref, watch } from "vue";
import { useIsSlideActive, useSlideContext } from "@slidev/client";
import Lens from "../components/Lens.vue";

const props = defineProps({
	event: { type: String, default: "" },
	date: { type: String, default: "" },
	tags: { type: [String, Array], default: "" },
});

const eventLine = computed(() => [props.event, props.date].filter(Boolean).join(", "));
const teamLine = computed(() => (Array.isArray(props.tags) ? props.tags.join(", ") : props.tags));

const isActive = useIsSlideActive();
const { $renderContext } = useSlideContext();
const animated = computed(() => $renderContext.value === "slide" || $renderContext.value === "presenter");
const played = ref(!animated.value);

watch(
	[isActive, animated],
	async ([active, anim]) => {
		if (!anim) {
			played.value = true;
			return;
		}
		played.value = false;
		if (!active) return;
		await nextTick();
		requestAnimationFrame(() => requestAnimationFrame(() => (played.value = true)));
	},
	{ immediate: true },
);
</script>

<template>
  <div class="slidev-layout mu mu-cover" :class="{ played }">
    <Lens :size="430" />
    <div class="cover-body">
      <slot />
    </div>
    <footer v-if="eventLine || teamLine" class="cover-meta">
      <span>{{ eventLine }}</span>
      <span>{{ teamLine }}</span>
    </footer>
  </div>
</template>

<style scoped>
.cover-body {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  height: 100%;
  padding-bottom: 1.5rem;
  text-align: center;
}
.cover-body :deep(h1) {
  max-width: 13ch;
  font-size: 3.75rem;
  line-height: 1.04;
}
.cover-body :deep(p) {
  margin-top: 1.5rem;
  color: var(--mu-dim);
  font-size: 1.5rem;
}
.cover-meta {
  position: absolute;
  right: 3rem;
  bottom: 2rem;
  left: 3rem;
  z-index: 1;
  display: flex;
  justify-content: space-between;
  color: var(--mu-dim);
  font-size: 1rem;
}

/* подзаголовок и низ проявляются после названия */
.cover-body :deep(p),
.cover-meta {
  opacity: 0;
  filter: blur(6px);
  transform: translateY(10px);
  transition:
    opacity 1s var(--mu-ease),
    filter 1s var(--mu-ease),
    transform 1.1s var(--mu-ease);
}
.cover-body :deep(p) {
  transition-delay: 1.05s;
}
.cover-meta {
  transition-delay: 1.4s;
}
.played .cover-body :deep(p),
.played .cover-meta {
  opacity: 1;
  filter: none;
  transform: none;
}

@media (prefers-reduced-motion: reduce) {
  .cover-body :deep(p),
  .cover-meta {
    filter: none;
    transform: none;
    transition: opacity 0.3s linear;
    transition-delay: 0s;
  }
}
</style>
