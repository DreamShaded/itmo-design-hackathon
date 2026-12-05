<script setup lang="ts">
// Линза — главный акцент колоды: кольцо из цветов палитры с мягким
// свечением, медленно вращается. Стоит по центру родителя, за текстом.
// Появляется только на титуле и на финальном слайде.
const props = defineProps({
	// диаметр кольца в px канваса Slidev (980×551)
	size: { type: Number, default: 440 },
});
</script>

<template>
  <div class="lens" :style="{ '--size': `${props.size}px` }" aria-hidden="true">
    <div class="glow"><div class="band" /></div>
    <div class="ring" />
  </div>
</template>

<style scoped>
.lens {
  position: absolute;
  top: 50%;
  left: 50%;
  width: var(--size);
  height: var(--size);
  transform: translate(-50%, -50%);
  pointer-events: none;
}
/* blur стоит на обёртке: фильтр применяется раньше маски, и если
   повесить его на сам замаскированный элемент, маска обрежет свечение */
.glow {
  position: absolute;
  inset: 0;
  filter: blur(26px);
  opacity: 0.6;
}
.band,
.ring {
  position: absolute;
  inset: 0;
  border-radius: 50%;
  background: var(--mu-spectrum);
  animation: lens-spin 40s linear infinite;
}
.band {
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 48px), #000 calc(100% - 20px), transparent 100%);
  mask: radial-gradient(farthest-side, transparent calc(100% - 48px), #000 calc(100% - 20px), transparent 100%);
}
.ring {
  -webkit-mask: radial-gradient(farthest-side, transparent calc(100% - 2px), #000 calc(100% - 1.5px));
  mask: radial-gradient(farthest-side, transparent calc(100% - 2px), #000 calc(100% - 1.5px));
}

@keyframes lens-spin {
  to {
    transform: rotate(1turn);
  }
}

@media (prefers-reduced-motion: reduce) {
  .band,
  .ring {
    animation: none;
  }
}
</style>
