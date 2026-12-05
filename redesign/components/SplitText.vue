<script setup lang="ts">
// Фраза, которая проявляется по словам: каждое слово выезжает снизу из-под
// маски строки с небольшой задержкой относительно предыдущего.
// Разбиваем только по обычному пробелу — неразрывные (&nbsp;) склеивают
// слова в один блок, как и в обычном тексте.
// Анимация идёт при входе на слайд в показе; в обзоре, превью и экспорте
// текст сразу на месте.
import { computed, nextTick, ref, watch } from "vue";
import { useIsSlideActive, useSlideContext } from "@slidev/client";

const props = defineProps({
	text: { type: String, required: true },
	tag: { type: String, default: "p" },
	// задержка старта, с — даём слайду проявиться
	delay: { type: Number, default: 0.3 },
	// шаг между словами, с
	stagger: { type: Number, default: 0.07 },
});

const words = computed(() => props.text.split(" ").filter(Boolean));

const isActive = useIsSlideActive();
const { $renderContext } = useSlideContext();
const animated = computed(() => $renderContext.value === "slide" || $renderContext.value === "presenter");

const shown = ref(!animated.value);

watch(
	[isActive, animated],
	async ([active, anim]) => {
		if (!anim) {
			shown.value = true;
			return;
		}
		shown.value = false;
		if (!active) return;
		// дать браузеру отрисовать скрытое состояние, иначе transition не сработает
		await nextTick();
		requestAnimationFrame(() => {
			requestAnimationFrame(() => {
				shown.value = true;
			});
		});
	},
	{ immediate: true },
);
</script>

<template>
  <component :is="props.tag" class="split" :class="{ shown }" :aria-label="props.text">
    <template v-for="(word, i) in words" :key="i">
      <span class="w" aria-hidden="true"><span class="wi" :style="{ transitionDelay: `${props.delay + i * props.stagger}s` }">{{ word }}</span></span>{{ i < words.length - 1 ? " " : "" }}
    </template>
  </component>
</template>

<style scoped>
.w {
  display: inline-block;
  overflow: hidden;
  /* запас под выносные элементы, чтобы маска не срезала «у», «д», «щ» */
  padding: 0.04em 0 0.14em;
  margin: -0.04em 0 -0.14em;
  vertical-align: top;
}
.wi {
  display: inline-block;
  transform: translateY(110%) rotate(4deg);
  transform-origin: 0 100%;
  opacity: 0;
  transition:
    transform 1.05s var(--mu-ease),
    opacity 0.7s var(--mu-ease);
}
.shown .wi {
  transform: none;
  opacity: 1;
}

@media (prefers-reduced-motion: reduce) {
  .wi {
    transform: none;
    transition: opacity 0.3s linear;
  }
}
</style>
