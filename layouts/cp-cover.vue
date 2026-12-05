<script setup lang="ts">
// Обложка: глитч-заголовок, мета события и перспективная неоновая сетка-пол.
// Фронтматтер (headmatter колоды или самого слайда):
//   event — название события, date — дата, tags — строка или массив тегов
import { computed } from "vue";
import HudChrome from "../components/HudChrome.vue";

const props = defineProps({
	event: { type: String, default: "" },
	date: { type: String, default: "" },
	tags: { type: [String, Array], default: "" },
});

const tagsLine = computed(() =>
	Array.isArray(props.tags) ? props.tags.join(" · ") : props.tags,
);
const metaLine = computed(() => [props.event, props.date].filter(Boolean).join(" // "));
</script>

<template>
  <div class="slidev-layout cp cp-cover">
    <div class="floor" aria-hidden="true" />
    <HudChrome minimal />
    <div class="cp-body cover-body">
      <div class="stripe" aria-hidden="true">HACKATHON BUILD</div>
      <slot />
      <div v-if="metaLine" class="meta">&gt; {{ metaLine }}<span class="caret" /></div>
      <div v-if="tagsLine" class="tags">{{ tagsLine }}</div>
    </div>
  </div>
</template>

<style scoped>
.cp-cover {
  overflow: hidden;
}
/* сетка-пол: две перспективные сетки уходят к горизонту */
.floor {
  position: absolute;
  left: -40%;
  right: -40%;
  bottom: -10%;
  height: 58%;
  transform: perspective(380px) rotateX(62deg);
  transform-origin: 50% 0;
  background-image:
    linear-gradient(var(--cp-magenta) 1px, transparent 1px),
    linear-gradient(90deg, var(--cp-magenta) 1px, transparent 1px);
  background-size: 48px 48px;
  opacity: 0.35;
  mask-image: linear-gradient(to bottom, transparent 0%, #000 45%);
  -webkit-mask-image: linear-gradient(to bottom, transparent 0%, #000 45%);
}
.cover-body {
  position: relative;
  z-index: 1;
  height: 100%;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: flex-start;
  padding-bottom: 5rem;
}
.stripe {
  display: inline-block;
  margin-bottom: 1.25rem;
  padding: 0.2rem 0.8rem;
  font-size: 1rem;
  font-weight: 700;
  letter-spacing: 0.18em;
  color: var(--cp-bg);
  background: var(--cp-yellow);
  clip-path: polygon(0 0, 100% 0, calc(100% - 10px) 100%, 0 100%);
}
.cover-body :deep(h1) {
  margin: 0 0 1rem;
  max-width: 22ch;
  font-size: 3.5rem;
  line-height: 1.02;
  text-transform: uppercase;
  text-wrap: balance;
}
.cover-body :deep(p) {
  margin: 0;
  color: var(--cp-text);
  font-size: 1.25rem;
}
.meta {
  margin-top: 1.5rem;
  font-size: 1.125rem;
  color: var(--cp-cyan);
}
.caret {
  display: inline-block;
  width: 0.6em;
  height: 1.1em;
  margin-left: 0.3em;
  vertical-align: -0.2em;
  background: var(--cp-cyan);
  animation: cp-blink 1.1s steps(2, start) infinite;
}
.tags {
  margin-top: 0.4rem;
  font-size: 1rem;
  color: var(--cp-dim);
}

@media (prefers-reduced-motion: reduce) {
  .caret {
    animation: none;
  }
}
</style>
