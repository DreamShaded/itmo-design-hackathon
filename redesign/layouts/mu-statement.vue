<script setup lang="ts">
// Одна фраза к залу на весь слайд, без заголовка. lens: true ставит
// за фразой большую линзу — так финал перекликается с титулом.
import Lens from "../components/Lens.vue";
import Progress from "../components/Progress.vue";

const props = defineProps({
	lens: { type: Boolean, default: false },
});
</script>

<template>
  <div class="slidev-layout mu">
    <Lens v-if="props.lens" :size="400" />
    <Progress />
    <div class="statement-body">
      <slot />
    </div>
  </div>
</template>

<style scoped>
.statement-body {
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
</style>
