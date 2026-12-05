<script setup lang="ts">
// Две колонки: основной слот слева, ::right:: справа.
// leftWidth — ширина левой колонки в CSS-единицах (по умолчанию 55%).
import { computed } from "vue";
import HudChrome from "../components/HudChrome.vue";

const props = defineProps({
	leftWidth: { type: String, default: "55%" },
	rightAlign: { type: String, default: "center" },
});

const rightAlignClass = computed(
	() =>
		({ top: "justify-start", center: "justify-center", bottom: "justify-end" })[props.rightAlign] ??
		"justify-center",
);
</script>

<template>
  <div class="slidev-layout cp">
    <HudChrome />
    <div class="cp-body cp-cols w-full h-full" :style="{ gridTemplateColumns: `${props.leftWidth} 1fr` }">
      <div class="flex flex-col justify-start min-w-0">
        <slot />
      </div>
      <div class="flex flex-col min-w-0" :class="rightAlignClass">
        <slot name="right" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.cp-cols {
  display: grid;
  gap: 2rem;
}
</style>
