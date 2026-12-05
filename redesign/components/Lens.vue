<script setup lang="ts">
// Линза — главный акцент колоды, живёт на титуле. WebGL-шейдер рисует
// три тонкие нити кольца: форма плывёт по 3D-шуму, выпуклости медленно
// набухают и сходят, цвета палитры дрейфуют по кругу, вся линза дышит.
// Кольцо видно сразу, без прорисовки: появляется вместе со слайдом.
//
// Анимация крутится, только пока слайд активен в показе или у презентера.
// В обзоре, превью и экспорте — один статичный кадр. prefers-reduced-motion
// тоже даёт статичный кадр. Нет WebGL или шейдер не собрался — CSS-кольцо.
import { computed, onBeforeUnmount, onMounted, ref, watch } from "vue";
import { useIsSlideActive, useSlideContext } from "@slidev/client";

const props = defineProps({
	// диаметр кольца в px канваса Slidev (980×551)
	size: { type: Number, default: 440 },
});

// радиус кольца в координатах шейдера (-1..1); вокруг остаётся место под свечение
const RING_RADIUS = 0.72;
const STATIC_TIME = 14;
const MAX_BACKING_PX = 1400;

const canvasSize = computed(() => Math.round(props.size / RING_RADIUS));

const VERT = `
attribute vec2 aPos;
varying vec2 vUv;
void main() {
  vUv = aPos * 0.5 + 0.5;
  gl_Position = vec4(aPos, 0.0, 1.0);
}`;

// snoise: webgl-noise (Ashima Arts, Stefan Gustavson), MIT
const FRAG = `
precision highp float;
varying vec2 vUv;
uniform float uTime;

vec3 mod289(vec3 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
vec4 mod289(vec4 x) { return x - floor(x * (1.0 / 289.0)) * 289.0; }
vec4 permute(vec4 x) { return mod289(((x * 34.0) + 1.0) * x); }
vec4 taylorInvSqrt(vec4 r) { return 1.79284291400159 - 0.85373472095314 * r; }

float snoise(vec3 v) {
  const vec2 C = vec2(1.0 / 6.0, 1.0 / 3.0);
  const vec4 D = vec4(0.0, 0.5, 1.0, 2.0);
  vec3 i = floor(v + dot(v, C.yyy));
  vec3 x0 = v - i + dot(i, C.xxx);
  vec3 g = step(x0.yzx, x0.xyz);
  vec3 l = 1.0 - g;
  vec3 i1 = min(g.xyz, l.zxy);
  vec3 i2 = max(g.xyz, l.zxy);
  vec3 x1 = x0 - i1 + C.xxx;
  vec3 x2 = x0 - i2 + C.yyy;
  vec3 x3 = x0 - D.yyy;
  i = mod289(i);
  vec4 p = permute(permute(permute(
            i.z + vec4(0.0, i1.z, i2.z, 1.0))
          + i.y + vec4(0.0, i1.y, i2.y, 1.0))
          + i.x + vec4(0.0, i1.x, i2.x, 1.0));
  float n_ = 0.142857142857;
  vec3 ns = n_ * D.wyz - D.xzx;
  vec4 j = p - 49.0 * floor(p * ns.z * ns.z);
  vec4 x_ = floor(j * ns.z);
  vec4 y_ = floor(j - 7.0 * x_);
  vec4 x = x_ * ns.x + ns.yyyy;
  vec4 y = y_ * ns.x + ns.yyyy;
  vec4 h = 1.0 - abs(x) - abs(y);
  vec4 b0 = vec4(x.xy, y.xy);
  vec4 b1 = vec4(x.zw, y.zw);
  vec4 s0 = floor(b0) * 2.0 + 1.0;
  vec4 s1 = floor(b1) * 2.0 + 1.0;
  vec4 sh = -step(h, vec4(0.0));
  vec4 a0 = b0.xzyw + s0.xzyw * sh.xxyy;
  vec4 a1 = b1.xzyw + s1.xzyw * sh.zzww;
  vec3 p0 = vec3(a0.xy, h.x);
  vec3 p1 = vec3(a0.zw, h.y);
  vec3 p2 = vec3(a1.xy, h.z);
  vec3 p3 = vec3(a1.zw, h.w);
  vec4 norm = taylorInvSqrt(vec4(dot(p0, p0), dot(p1, p1), dot(p2, p2), dot(p3, p3)));
  p0 *= norm.x; p1 *= norm.y; p2 *= norm.z; p3 *= norm.w;
  vec4 m = max(0.6 - vec4(dot(x0, x0), dot(x1, x1), dot(x2, x2), dot(x3, x3)), 0.0);
  m = m * m;
  return 42.0 * dot(m * m, vec4(dot(p0, x0), dot(p1, x1), dot(p2, x2), dot(p3, x3)));
}

// палитра колоды по кругу: cyan → violet → magenta → yellow → cyan
vec3 palette(float x) {
  vec3 c0 = vec3(0.000, 0.941, 1.000);
  vec3 c1 = vec3(0.616, 0.302, 1.000);
  vec3 c2 = vec3(1.000, 0.165, 0.427);
  vec3 c3 = vec3(0.976, 0.941, 0.008);
  float s = fract(x) * 4.0;
  float f = smoothstep(0.0, 1.0, fract(s));
  if (s < 1.0) return mix(c0, c1, f);
  if (s < 2.0) return mix(c1, c2, f);
  if (s < 3.0) return mix(c2, c3, f);
  return mix(c3, c0, f);
}

float hash(vec2 p) {
  return fract(sin(dot(p, vec2(12.9898, 78.233))) * 43758.5453);
}

void main() {
  vec2 p = (vUv - 0.5) * 2.0;
  float r = length(p);
  float a = atan(p.y, p.x);
  float t = uTime;

  // направление на окружности, медленно вращаем: рельеф ползёт по кругу
  float rot = t * 0.05;
  vec2 dir = vec2(cos(a + rot), sin(a + rot));

  // выпуклости: редкие, большие, набухают и сходят
  float swell = smoothstep(0.2, 0.9, snoise(vec3(dir * 0.85 - 3.0, t * 0.075)) * 0.5 + 0.5);
  // дыхание всей линзы
  float breath = 1.0 + 0.012 * sin(t * 0.6);

  vec3 col = vec3(0.0);
  for (int i = 0; i < 3; i++) {
    float fi = float(i);
    float n1 = snoise(vec3(dir * 1.1, t * 0.11 + fi * 0.41));
    float n2 = snoise(vec3(dir * 2.4 + 7.0, t * 0.19 - fi * 0.23));
    float R = (0.72 + n1 * 0.018 + n2 * 0.006 + swell * (0.034 + 0.012 * n1)) * breath;
    float d = abs(r - R);
    float w = 0.0042 + 0.0022 * fi;
    float core = exp(-(d * d) / (w * w));
    float glow = exp(-d / (0.05 + 0.025 * fi)) * 0.3;
    float hue = a / 6.2831853 + t * 0.025 + 0.06 * sin(t * 0.13) + fi * 0.07 + n1 * 0.05;
    float strength = i == 0 ? 1.0 : (i == 1 ? 0.5 : 0.28);
    col += palette(hue) * (core + glow) * strength;
  }

  // едва заметная дымка внутри линзы — стекло, а не дырка
  float haze = smoothstep(0.75, 0.05, r) * 0.05;
  col += palette(a / 6.2831853 + t * 0.02 + 0.5) * haze;

  // мягкая тональная компрессия: яркие места не выгорают в белое
  col = 1.0 - exp(-col * 1.25);
  // дизеринг против полос на градиентах свечения
  col += (hash(gl_FragCoord.xy + fract(t)) - 0.5) / 255.0;
  col = max(col, 0.0);
  float alpha = clamp(max(col.r, max(col.g, col.b)), 0.0, 1.0);
  gl_FragColor = vec4(min(col, vec3(alpha)), alpha);
}`;

const canvas = ref<HTMLCanvasElement | null>(null);
const fallback = ref(false);

const isActive = useIsSlideActive();
const { $renderContext } = useSlideContext();

const prefersReducedMotion =
	typeof window !== "undefined" &&
	typeof window.matchMedia === "function" &&
	window.matchMedia("(prefers-reduced-motion: reduce)").matches;

const live = computed(
	() => !prefersReducedMotion && ($renderContext.value === "slide" || $renderContext.value === "presenter"),
);

let gl: WebGLRenderingContext | null = null;
let uTime: WebGLUniformLocation | null = null;
let raf = 0;
let clockStart = 0;

function compile(ctx: WebGLRenderingContext, type: number, source: string): WebGLShader | null {
	const shader = ctx.createShader(type);
	if (!shader) return null;
	ctx.shaderSource(shader, source);
	ctx.compileShader(shader);
	if (!ctx.getShaderParameter(shader, ctx.COMPILE_STATUS)) {
		console.warn("[Lens] shader compile failed:", ctx.getShaderInfoLog(shader));
		ctx.deleteShader(shader);
		return null;
	}
	return shader;
}

function init(el: HTMLCanvasElement): boolean {
	const ctx = el.getContext("webgl", {
		alpha: true,
		premultipliedAlpha: true,
		antialias: false,
		// кадр должен оставаться в буфере для скриншотов экспорта
		preserveDrawingBuffer: true,
	});
	if (!ctx) return false;
	const vs = compile(ctx, ctx.VERTEX_SHADER, VERT);
	const fs = compile(ctx, ctx.FRAGMENT_SHADER, FRAG);
	if (!vs || !fs) return false;
	const program = ctx.createProgram();
	if (!program) return false;
	ctx.attachShader(program, vs);
	ctx.attachShader(program, fs);
	ctx.linkProgram(program);
	if (!ctx.getProgramParameter(program, ctx.LINK_STATUS)) {
		console.warn("[Lens] program link failed:", ctx.getProgramInfoLog(program));
		return false;
	}
	ctx.useProgram(program);

	// один треугольник, перекрывающий весь вьюпорт
	const buffer = ctx.createBuffer();
	ctx.bindBuffer(ctx.ARRAY_BUFFER, buffer);
	ctx.bufferData(ctx.ARRAY_BUFFER, new Float32Array([-1, -1, 3, -1, -1, 3]), ctx.STATIC_DRAW);
	const aPos = ctx.getAttribLocation(program, "aPos");
	ctx.enableVertexAttribArray(aPos);
	ctx.vertexAttribPointer(aPos, 2, ctx.FLOAT, false, 0, 0);

	uTime = ctx.getUniformLocation(program, "uTime");
	gl = ctx;
	return true;
}

// Slidev масштабирует слайд через transform, поэтому реальный размер
// берём из getBoundingClientRect и подгоняем буфер под него
function syncBackingSize(el: HTMLCanvasElement) {
	const rect = el.getBoundingClientRect();
	const dpr = window.devicePixelRatio || 1;
	const px = Math.max(64, Math.min(MAX_BACKING_PX, Math.round(rect.width * dpr)));
	if (el.width !== px || el.height !== px) {
		el.width = px;
		el.height = px;
	}
}

function draw(time: number) {
	const el = canvas.value;
	if (!gl || !el) return;
	syncBackingSize(el);
	gl.viewport(0, 0, el.width, el.height);
	gl.uniform1f(uTime, time);
	gl.drawArrays(gl.TRIANGLES, 0, 3);
}

function frame(now: number) {
	draw((now - clockStart) / 1000 + STATIC_TIME);
	raf = requestAnimationFrame(frame);
}

function stop() {
	if (raf) cancelAnimationFrame(raf);
	raf = 0;
}

function sync() {
	if (!gl) return;
	stop();
	if (live.value && isActive.value) {
		raf = requestAnimationFrame(frame);
	} else {
		// неактивный слайд, обзор, превью, экспорт — статичный кадр
		draw((performance.now() - clockStart) / 1000 + STATIC_TIME);
	}
}

function onContextLost(event: Event) {
	event.preventDefault();
	stop();
	gl = null;
	fallback.value = true;
}

onMounted(() => {
	clockStart = performance.now();
	const el = canvas.value;
	if (!el || !init(el)) {
		fallback.value = true;
		return;
	}
	el.addEventListener("webglcontextlost", onContextLost);
	sync();
});

watch([isActive, live], sync);

onBeforeUnmount(() => {
	stop();
	canvas.value?.removeEventListener("webglcontextlost", onContextLost);
	gl?.getExtension("WEBGL_lose_context")?.loseContext();
	gl = null;
});
</script>

<template>
  <div class="lens" :style="{ '--box': `${canvasSize}px`, '--ring': `${props.size}px` }" aria-hidden="true">
    <canvas v-if="!fallback" ref="canvas" class="gl" />
    <div v-else class="css-ring">
      <div class="glow"><div class="band" /></div>
      <div class="ring" />
    </div>
  </div>
</template>

<style scoped>
.lens {
  position: absolute;
  top: 50%;
  left: 50%;
  width: var(--box);
  height: var(--box);
  transform: translate(-50%, -50%);
  pointer-events: none;
}
.gl {
  display: block;
  width: 100%;
  height: 100%;
}

/* запасное CSS-кольцо, если WebGL недоступен */
.css-ring {
  position: absolute;
  top: 50%;
  left: 50%;
  width: var(--ring);
  height: var(--ring);
  transform: translate(-50%, -50%);
}
/* blur на обёртке: фильтр применяется раньше маски, и если повесить его
   на сам замаскированный элемент, маска обрежет свечение */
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
