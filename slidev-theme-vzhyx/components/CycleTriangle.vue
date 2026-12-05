<script setup lang="ts">
import { computed } from 'vue'

const props = withDefaults(defineProps<{
  top?: string
  left?: string
  right?: string
}>(), {
  top: 'ситуации',
  left: 'анализ',
  right: 'что делать',
})

const HALF = 70 // половина стороны квадрата (сторона 140)
const GAP = 8   // зазор стрелки от квадрата

// Центры узлов образуют равносторонний треугольник:
// вершина сверху по центру, два нижних узла на одном уровне.
// h = B * √3/2, где B — расстояние между нижними центрами (300).
const nodes = {
  top: { x: 360, y: 100 },
  left: { x: 210, y: 360 },
  right: { x: 510, y: 360 },
}

interface Pt { x: number; y: number }

// Точка на границе квадрата (метрика Чебышёва) в сторону цели + зазор.
function edge(from: Pt, to: Pt): Pt {
  const dx = to.x - from.x
  const dy = to.y - from.y
  const s = (HALF + GAP) / Math.max(Math.abs(dx), Math.abs(dy))
  return { x: from.x + dx * s, y: from.y + dy * s }
}

function arrow(from: Pt, to: Pt) {
  const a = edge(from, to)
  const b = edge(to, from)
  return { x1: a.x, y1: a.y, x2: b.x, y2: b.y }
}

const arrows = computed(() => ({
  toLeft: arrow(nodes.top, nodes.left),    // ситуации → анализ
  toRight: arrow(nodes.left, nodes.right), // анализ → что делать
  toTop: arrow(nodes.right, nodes.top),    // что делать → ситуации (замыкает цикл)
}))
</script>

<template>
  <div class="cycle-triangle">
    <svg viewBox="0 0 720 460" width="100%">
      <defs>
        <marker
          id="ct-head" viewBox="0 0 10 10" refX="9" refY="5"
          markerWidth="7" markerHeight="7" orient="auto"
        >
          <path class="ct-head" d="M0,0 L10,5 L0,10 z" />
        </marker>
      </defs>

      <!-- Вершина: ситуации — видна сразу -->
      <g>
        <rect class="ct-node" :x="nodes.top.x - HALF" :y="nodes.top.y - HALF" :width="HALF * 2" :height="HALF * 2" />
        <text class="ct-label" :x="nodes.top.x" :y="nodes.top.y" text-anchor="middle" dominant-baseline="central">{{ top }}</text>
      </g>

      <!-- Клик 1: стрелка ситуации → анализ + узел «анализ» -->
      <g v-click>
        <line class="ct-arrow" :x1="arrows.toLeft.x1" :y1="arrows.toLeft.y1" :x2="arrows.toLeft.x2" :y2="arrows.toLeft.y2" marker-end="url(#ct-head)" />
        <rect class="ct-node" :x="nodes.left.x - HALF" :y="nodes.left.y - HALF" :width="HALF * 2" :height="HALF * 2" />
        <text class="ct-label" :x="nodes.left.x" :y="nodes.left.y" text-anchor="middle" dominant-baseline="central">{{ left }}</text>
      </g>

      <!-- Клик 2: стрелка анализ → что делать, узел + замыкающая стрелка к ситуациям -->
      <g v-click>
        <line class="ct-arrow" :x1="arrows.toRight.x1" :y1="arrows.toRight.y1" :x2="arrows.toRight.x2" :y2="arrows.toRight.y2" marker-end="url(#ct-head)" />
        <rect class="ct-node" :x="nodes.right.x - HALF" :y="nodes.right.y - HALF" :width="HALF * 2" :height="HALF * 2" />
        <text class="ct-label" :x="nodes.right.x" :y="nodes.right.y" text-anchor="middle" dominant-baseline="central">{{ right }}</text>
        <line class="ct-arrow" :x1="arrows.toTop.x1" :y1="arrows.toTop.y1" :x2="arrows.toTop.x2" :y2="arrows.toTop.y2" marker-end="url(#ct-head)" />
      </g>
    </svg>
  </div>
</template>

<style scoped>
.cycle-triangle {
  max-width: 640px;
  margin: 0.5rem auto 0;
}

/* Стрелки — синие, как акцентные буллеты списков. */
.ct-arrow {
  stroke: var(--blue);
  stroke-width: 2;
  fill: none;
}

.ct-head {
  fill: var(--blue);
}

/* Узлы — квадраты, минималистичный фон, приглушённый синий контур. */
.ct-node {
  fill: var(--surface-2, transparent);
  stroke: var(--blue);
  stroke-opacity: 0.5;
  stroke-width: 1.5;
}

.ct-label {
  fill: var(--color);
  font: 500 20px 'JetBrains Mono', monospace;
}
</style>
