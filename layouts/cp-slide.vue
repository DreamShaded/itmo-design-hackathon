<script setup lang="ts">
// Обычный слайд: тёмная сетка + HUD. Контракт contentPos / contentAlign
// тот же, что у simple-slide в соседних докладах, но по умолчанию контент
// сверху и по центру: так автор просит раскладывать эту колоду.
import { computed } from "vue";
import HudChrome from "../components/HudChrome.vue";

const props = defineProps({
	contentPos: { type: String, default: "top" },
	contentAlign: { type: String, default: "center" },
});

const posClass = computed(
	() =>
		({ top: "justify-start", center: "justify-center", bottom: "justify-end" })[props.contentPos] ??
		"justify-start",
);
const alignClass = computed(() =>
	props.contentAlign === "center" ? "items-center text-center" : "items-start text-left",
);
</script>

<template>
  <div class="slidev-layout cp">
    <HudChrome />
    <div class="cp-body w-full h-full flex flex-col" :class="[posClass, alignClass]">
      <slot />
    </div>
  </div>
</template>
