<script setup lang="ts">
// Обычный слайд: прогресс в углу, контент по умолчанию сверху и по центру —
// так автор просит раскладывать колоду. Контракт contentPos / contentAlign
// тот же, что у cp-slide в первой версии.
import { computed } from "vue";
import Progress from "../components/Progress.vue";

const props = defineProps({
	contentPos: { type: String, default: "top" },
	contentAlign: { type: String, default: "center" },
});

const justify = computed(
	() => ({ top: "flex-start", center: "center", bottom: "flex-end" })[props.contentPos] ?? "flex-start",
);
const align = computed(() => (props.contentAlign === "left" ? "flex-start" : "center"));
const textAlign = computed(() => (props.contentAlign === "left" ? "left" : "center"));
</script>

<template>
  <div class="slidev-layout mu">
    <Progress />
    <div class="mu-body" :style="{ justifyContent: justify, alignItems: align, textAlign }">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.mu-body {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  width: 100%;
  height: 100%;
}
</style>
