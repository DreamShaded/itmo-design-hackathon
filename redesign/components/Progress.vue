<script setup lang="ts">
// Маленькая линза в углу: дуга показывает, какая часть доклада пройдена.
// Номер берём из контекста слайда ($page), а не из навигации: в обзоре и
// при экспорте все слайды рендерятся разом, и «текущий» у них общий.
import { computed } from "vue";
import { useNav, useSlideContext } from "@slidev/client";

const R = 9;
const CIRCUMFERENCE = 2 * Math.PI * R;

const { $page } = useSlideContext();
const { total } = useNav();

const ratio = computed(() => (total.value > 0 ? Math.min(1, $page.value / total.value) : 0));
// все слайды смонтированы одновременно — id градиента должен быть уникальным
const gradientId = computed(() => `mu-progress-${$page.value}`);
</script>

<template>
  <div class="progress" aria-hidden="true">
    <svg width="24" height="24" viewBox="0 0 24 24">
      <defs>
        <linearGradient :id="gradientId" x1="0" y1="0" x2="1" y2="1">
          <stop offset="0" stop-color="#00f0ff" />
          <stop offset="0.5" stop-color="#9d4dff" />
          <stop offset="1" stop-color="#ff2a6d" />
        </linearGradient>
      </defs>
      <circle cx="12" cy="12" :r="R" class="track" />
      <circle
        cx="12"
        cy="12"
        :r="R"
        class="arc"
        :stroke="`url(#${gradientId})`"
        :stroke-dasharray="CIRCUMFERENCE"
        :stroke-dashoffset="CIRCUMFERENCE * (1 - ratio)"
      />
    </svg>
    <span class="count"><span class="current">{{ $page }}</span> / {{ total }}</span>
  </div>
</template>

<style scoped>
.progress {
  position: absolute;
  top: 1.5rem;
  right: 2rem;
  z-index: 3;
  display: flex;
  align-items: center;
  gap: 0.625rem;
  color: var(--mu-dim);
  font-family: var(--mu-body);
  font-size: 1rem;
  font-variant-numeric: tabular-nums;
}
/* номер слайда всегда шириной в две цифры: при переходе 9 → 10 блок
   не сдвигается (цифры моноширинные за счёт tabular-nums) */
.current {
  display: inline-block;
  min-width: 2ch;
  text-align: right;
}
svg {
  transform: rotate(-90deg);
}
circle {
  fill: none;
  stroke-width: 2.5;
}
.track {
  stroke: rgba(232, 246, 255, 0.12);
}
.arc {
  stroke-linecap: round;
}
</style>
