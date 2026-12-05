<script setup lang="ts">
// Титул: линза по центру, название поверх неё, внизу событие и команда.
// Фронтматтер (headmatter колоды или самого слайда):
//   event — название события, date — дата, tags — строка или массив
import { computed } from "vue";
import Lens from "../components/Lens.vue";

const props = defineProps({
	event: { type: String, default: "" },
	date: { type: String, default: "" },
	tags: { type: [String, Array], default: "" },
});

const eventLine = computed(() => [props.event, props.date].filter(Boolean).join(", "));
const teamLine = computed(() => (Array.isArray(props.tags) ? props.tags.join(", ") : props.tags));
</script>

<template>
  <div class="slidev-layout mu mu-cover">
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
</style>
