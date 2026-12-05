<script setup lang="ts">
// HUD поверх слайда: уголки-скобки, шапка с текущим актом и номером
// последовательности, полоска прогресса и индикатор «сеть онлайн».
// Номер берём из контекста самого слайда ($page), а не из навигации:
// в обзоре и при экспорте все слайды рендерятся одновременно, и
// «текущий» у них общий.
import { computed } from "vue";
import { useNav, useSlideContext } from "@slidev/client";

const props = defineProps({
	// на обложке шапка не нужна — там свой крупный текст
	minimal: { type: Boolean, default: false },
});

const TAG = "ITMO//DESIGN_HACK";
const FALLBACK_ACT = { act: "00", title: "BOOT" };

const { $page } = useSlideContext();
const { slides, total } = useNav();

// Акт = ближайший предыдущий слайд (включая текущий) с act во фронтматтере.
// Обычно это cp-chapter, но act / actTitle можно задать на любом layout'е —
// например, на первом слайде акта без отдельного разделителя.
const act = computed(() => {
	for (let i = $page.value - 1; i >= 0; i--) {
		const fm = slides.value[i]?.meta?.slide?.frontmatter;
		if (fm?.act !== undefined) {
			return {
				act: String(fm.act).padStart(2, "0"),
				title: String(fm.actTitle ?? ""),
			};
		}
	}
	return FALLBACK_ACT;
});

const seq = computed(() => String($page.value).padStart(2, "0"));
const totalPadded = computed(() => String(total.value).padStart(2, "0"));
const progress = computed(() =>
	total.value > 0 ? Math.min(100, Math.round(($page.value / total.value) * 100)) : 0,
);
</script>

<template>
  <div class="hud" aria-hidden="true">
    <span class="corner tl" />
    <span class="corner tr" />
    <span class="corner bl" />
    <span class="corner br" />

    <div v-if="!props.minimal" class="head">
      <span class="tag">{{ TAG }}</span>
      <span class="node">NODE_{{ act.act }}<template v-if="act.title"> · {{ act.title }}</template></span>
      <span class="seq">SEQ {{ seq }}/{{ totalPadded }}</span>
    </div>

    <div v-if="!props.minimal" class="foot">
      <span class="status"><i class="dot" />ONLINE</span>
      <span class="bar"><span class="fill" :style="{ width: `${progress}%` }" /></span>
    </div>
  </div>
</template>

<style scoped>
.hud {
  position: absolute;
  inset: 0;
  pointer-events: none;
  z-index: 0;
  font-family: "JetBrains Mono", monospace;
  font-size: 1rem;
  letter-spacing: 0.06em;
  color: var(--cp-dim);
}

.corner {
  position: absolute;
  width: 22px;
  height: 22px;
  border: 0 solid var(--cp-cyan);
  opacity: 0.85;
}
.tl { top: 0.75rem; left: 0.75rem; border-top-width: 2px; border-left-width: 2px; }
.tr { top: 0.75rem; right: 0.75rem; border-top-width: 2px; border-right-width: 2px; }
.bl { bottom: 0.75rem; left: 0.75rem; border-bottom-width: 2px; border-left-width: 2px; }
.br { bottom: 0.75rem; right: 0.75rem; border-bottom-width: 2px; border-right-width: 2px; }

.head {
  position: absolute;
  top: 0.85rem;
  left: 2.75rem;
  right: 2.75rem;
  display: flex;
  align-items: baseline;
  gap: 1.25rem;
  white-space: nowrap;
}
.tag {
  color: var(--cp-magenta);
  font-weight: 700;
}
.node {
  flex: 1;
  overflow: hidden;
  text-overflow: ellipsis;
}
.seq {
  color: var(--cp-yellow);
  font-variant-numeric: tabular-nums;
}

.foot {
  position: absolute;
  bottom: 0.85rem;
  left: 2.75rem;
  right: 2.75rem;
  display: flex;
  align-items: center;
  gap: 1rem;
}
.status {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
}
.dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: var(--cp-cyan);
  box-shadow: 0 0 8px var(--cp-cyan);
  animation: cp-blink 1.6s steps(2, start) infinite;
}
.bar {
  flex: 1;
  height: 3px;
  background: var(--cp-line-dim);
}
.fill {
  display: block;
  height: 100%;
  background: linear-gradient(90deg, var(--cp-magenta), var(--cp-cyan));
  box-shadow: 0 0 8px var(--cp-magenta);
}

@media (prefers-reduced-motion: reduce) {
  .dot {
    animation: none;
  }
}
</style>
