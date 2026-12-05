<script setup lang="ts">
// Разделитель акта: огромный контурный номер, заголовок акта и
// декоративная «загрузка модуля». Фронтматтер:
//   act      — номер акта (число или строка), попадает в HUD как NODE_XX
//   actTitle — короткое латинское имя акта для HUD (BRIEF, CONCEPT…)
import { computed } from "vue";
import HudChrome from "../components/HudChrome.vue";

const props = defineProps({
	act: { type: [String, Number], default: "" },
	actTitle: { type: String, default: "" },
});

const num = computed(() => String(props.act).padStart(2, "0"));
</script>

<template>
  <div class="slidev-layout cp cp-chapter">
    <HudChrome />
    <div class="cp-body chapter-body">
      <div class="num" aria-hidden="true">{{ num }}</div>
      <div class="info">
        <div class="kicker">// MODULE_{{ num }}<template v-if="props.actTitle"> :: {{ props.actTitle }}</template></div>
        <slot />
        <div class="loader" aria-hidden="true">
          <span class="loader-fill" />
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.chapter-body {
  height: 100%;
  display: flex;
  align-items: center;
  gap: 2.5rem;
}
.num {
  flex: 0 0 auto;
  font-family: "JetBrains Mono", monospace;
  font-weight: 800;
  font-size: 13rem;
  line-height: 0.85;
  letter-spacing: -0.06em;
  color: transparent;
  -webkit-text-stroke: 2px var(--cp-magenta);
  text-shadow:
    0 0 18px rgba(255, 42, 109, 0.55),
    6px 6px 0 rgba(0, 240, 255, 0.18);
}
.info {
  flex: 1;
  min-width: 0;
}
.kicker {
  font-size: 1rem;
  letter-spacing: 0.12em;
  color: var(--cp-cyan);
  margin-bottom: 0.75rem;
}
.info :deep(h1),
.info :deep(h2) {
  margin: 0 0 0.5rem;
  font-size: 3rem;
  line-height: 1.05;
  text-transform: uppercase;
}
.info :deep(p) {
  color: var(--cp-dim);
  margin: 0;
}
.loader {
  margin-top: 1.5rem;
  height: 10px;
  max-width: 420px;
  border: 1px solid var(--cp-cyan);
  padding: 2px;
}
.loader-fill {
  display: block;
  height: 100%;
  width: 72%;
  background: repeating-linear-gradient(
    90deg,
    var(--cp-cyan) 0 10px,
    transparent 10px 14px
  );
  box-shadow: 0 0 10px rgba(0, 240, 255, 0.5);
}
</style>
