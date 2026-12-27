<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref } from 'vue';

const MIN_SCALE = 0.85;
const MAX_SCALE = 1.25;
const SCALE_EPSILON = 0.001;
const clamp = (value, min, max) => Math.min(max, Math.max(min, value));

const stageEl = ref(null);
const mascotBtn = ref(null);

const reducedMotion = ref(false);
const scale = ref(1);
const rotX = ref(0);
const rotY = ref(0);
const dragRotate = ref(0);
const particles = ref([]);
const toast = ref('');

const drag = reactive({ active: false, startX: 0, startY: 0, moved: false });

const seasons = [
  { key: 'winter', label: '冬 · 元旦', current: true },
  { key: 'spring', label: '春 · 花信', current: false },
  { key: 'summer', label: '夏 · 海风', current: false },
  { key: 'autumn', label: '秋 · 枫叶', current: false },
];

let mediaQuery = null;
let removeMediaListener = null;
let toastTimer = 0;
let bounceTimer = 0;
let particleSeq = 0;
const particleTimers = new Set();

const mascotStyle = computed(() => {
  if (reducedMotion.value) {
    return { transform: `scale(${scale.value})` };
  }
  return {
    transform:
      `perspective(900px) translate3d(${(rotY.value * 0.9).toFixed(2)}px, ${(rotX.value * 0.7).toFixed(2)}px, 0) ` +
      `rotateX(${rotX.value.toFixed(2)}deg) rotateY(${rotY.value.toFixed(2)}deg) ` +
      `rotate(${dragRotate.value.toFixed(2)}deg) scale(${scale.value})`,
  };
});

const stageVars = computed(() => {
  if (reducedMotion.value) return {};
  return {
    '--stage-px': `${(rotY.value * 1.4).toFixed(2)}px`,
    '--stage-py': `${(rotX.value * 1.4).toFixed(2)}px`,
  };
});

const canZoomIn = computed(() => scale.value < MAX_SCALE - SCALE_EPSILON);
const canZoomOut = computed(() => scale.value > MIN_SCALE + SCALE_EPSILON);

function resetTilt() {
  rotX.value = 0;
  rotY.value = 0;
  dragRotate.value = 0;
}

function onPointerDown(event) {
  if (reducedMotion.value) return;
  if (event.pointerType === 'mouse' && event.button !== 0) return;
  const target = event.target;
  if (target && typeof target.closest === 'function' && target.closest('.stage-controls')) return;
  drag.active = true;
  drag.moved = false;
  drag.startX = event.clientX;
  drag.startY = event.clientY;
  window.addEventListener('pointerup', endDrag);
  window.addEventListener('pointercancel', endDrag);
}

function onPointerMove(event) {
  if (reducedMotion.value) return;
  if (drag.active) {
    const dx = event.clientX - drag.startX;
    const dy = event.clientY - drag.startY;
    if (Math.abs(dx) + Math.abs(dy) > 6) drag.moved = true;
    rotY.value = clamp(dx * 0.12, -14, 14);
    rotX.value = clamp(-dy * 0.08, -10, 10);
    dragRotate.value = clamp(dx * 0.06, -8, 8);
    return;
  }
  if (event.pointerType !== 'mouse' || !stageEl.value) return;
  const rect = stageEl.value.getBoundingClientRect();
  if (!rect.width || !rect.height) return;
  const nx = (event.clientX - rect.left) / rect.width - 0.5;
  const ny = (event.clientY - rect.top) / rect.height - 0.5;
  rotY.value = clamp(nx * 14, -7, 7);
  rotX.value = clamp(-ny * 12, -6, 6);
}

function endDrag() {
  window.removeEventListener('pointerup', endDrag);
  window.removeEventListener('pointercancel', endDrag);
  if (!drag.active) return;
  drag.active = false;
  resetTilt();
  if (drag.moved) {
    window.setTimeout(() => {
      drag.moved = false;
    }, 80);
  }
}

function onPointerLeave() {
  if (drag.active) return;
  resetTilt();
}

function triggerBounce() {
  const el = mascotBtn.value;
  if (!el) return;
  el.classList.remove('is-bouncing');
  void el.offsetWidth;
  el.classList.add('is-bouncing');
  window.clearTimeout(bounceTimer);
  bounceTimer = window.setTimeout(() => {
    el.classList.remove('is-bouncing');
  }, 620);
}

function spawnParticles(event) {
  if (!stageEl.value || !event || !event.currentTarget) return;
  const stageRect = stageEl.value.getBoundingClientRect();
  const targetRect = event.currentTarget.getBoundingClientRect();
  const x = targetRect.left - stageRect.left + targetRect.width / 2;
  const y = targetRect.top - stageRect.top + targetRect.height * 0.42;

  const items = [];
  for (let i = 0; i < 10; i += 1) {
    const angle = (Math.PI * 2 * i) / 10 + Math.random() * 0.35;
    const distance = 48 + Math.random() * 40;
    items.push({
      id: (particleSeq += 1),
      kind: i % 3 === 0 ? 'star' : 'flake',
      style: {
        '--particle-x': `${x}px`,
        '--particle-y': `${y}px`,
        '--dx': `${(Math.cos(angle) * distance).toFixed(1)}px`,
        '--dy': `${(Math.sin(angle) * distance - 12).toFixed(1)}px`,
        '--rot': `${Math.round(Math.random() * 160 - 80)}deg`,
        '--particle-color': i % 3 === 0 ? 'var(--gold)' : i % 2 === 0 ? 'var(--accent)' : 'var(--berry)',
      },
    });
  }
  particles.value = [...particles.value, ...items];
  const ids = new Set(items.map((item) => item.id));
  const timer = window.setTimeout(() => {
    particles.value = particles.value.filter((item) => !ids.has(item.id));
    particleTimers.delete(timer);
  }, 800);
  particleTimers.add(timer);
}

function onMascotClick(event) {
  if (drag.moved) {
    drag.moved = false;
    return;
  }
  if (reducedMotion.value) return;
  triggerBounce();
  spawnParticles(event);
}

function zoomIn() {
  scale.value = clamp(Math.round((scale.value + 0.1) * 100) / 100, MIN_SCALE, MAX_SCALE);
}

function zoomOut() {
  scale.value = clamp(Math.round((scale.value - 0.1) * 100) / 100, MIN_SCALE, MAX_SCALE);
}

function resetView() {
  scale.value = 1;
  resetTilt();
  window.clearTimeout(bounceTimer);
  if (mascotBtn.value) mascotBtn.value.classList.remove('is-bouncing');
}

function clearToast() {
  window.clearTimeout(toastTimer);
  toast.value = '';
}

function selectSeason(season) {
  if (season.current) {
    clearToast();
    return;
  }
  toast.value = `${season.label}，即将上线`;
  window.clearTimeout(toastTimer);
  toastTimer = window.setTimeout(() => {
    toast.value = '';
  }, 2600);
}

onMounted(() => {
  mediaQuery = window.matchMedia('(prefers-reduced-motion: reduce)');
  reducedMotion.value = mediaQuery.matches;
  const handleChange = (event) => {
    reducedMotion.value = event.matches;
    if (event.matches) {
      resetTilt();
      particles.value = [];
      if (mascotBtn.value) mascotBtn.value.classList.remove('is-bouncing');
    }
  };
  mediaQuery.addEventListener('change', handleChange);
  removeMediaListener = () => mediaQuery.removeEventListener('change', handleChange);
});

onBeforeUnmount(() => {
  if (removeMediaListener) removeMediaListener();
  window.removeEventListener('pointerup', endDrag);
  window.removeEventListener('pointercancel', endDrag);
  window.clearTimeout(toastTimer);
  window.clearTimeout(bounceTimer);
  particleTimers.forEach((timer) => window.clearTimeout(timer));
  particleTimers.clear();
});
</script>

<template>
  <section class="seasonal-stage" aria-label="季节互动舞台">
    <div
      ref="stageEl"
      class="stage-visual"
      :class="{ 'is-dragging': drag.active }"
      :style="stageVars"
      @pointerdown="onPointerDown"
      @pointermove="onPointerMove"
      @pointerleave="onPointerLeave"
    >
      <span class="stage-halo-outer" aria-hidden="true"></span>
      <span class="stage-halo-inner" aria-hidden="true"></span>
      <span class="stage-ground" aria-hidden="true"></span>

      <button
        ref="mascotBtn"
        type="button"
        class="stage-mascot-btn"
        :class="{ 'is-dragging': drag.active }"
        :style="mascotStyle"
        aria-label="和元旦雪人互动"
        aria-describedby="stage-hint"
        @click="onMascotClick"
      >
        <img
          class="stage-mascot"
          src="/seasonal/mascot-christmas.png"
          alt="元旦主题的雪人角色公仔"
          width="529"
          height="835"
          fetchpriority="high"
          draggable="false"
        />
      </button>

      <span class="stage-snow s1" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round">
          <path d="M12 2.5v19M4.3 6.8l15.4 10.4M19.7 6.8 4.3 17.2" />
        </svg>
      </span>
      <span class="stage-snow s2" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round">
          <path d="M12 2.5v19M4.3 6.8l15.4 10.4M19.7 6.8 4.3 17.2" />
        </svg>
      </span>
      <span class="stage-snow s3" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round">
          <path d="M12 2.5v19M4.3 6.8l15.4 10.4M19.7 6.8 4.3 17.2" />
        </svg>
      </span>
      <span class="stage-snow s4" aria-hidden="true">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round">
          <path d="M12 2.5v19M4.3 6.8l15.4 10.4M19.7 6.8 4.3 17.2" />
        </svg>
      </span>

      <span class="stage-badge">
        <span class="badge-dot" aria-hidden="true"></span>
        WINTER · 元旦限定
      </span>

      <div class="stage-controls" role="group" aria-label="角色视图控制">
        <button
          type="button"
          class="icon-btn"
          aria-label="放大角色"
          title="放大"
          :disabled="!canZoomIn"
          @click="zoomIn"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
            <path d="M12 5v14M5 12h14" />
          </svg>
        </button>
        <button
          type="button"
          class="icon-btn"
          aria-label="缩小角色"
          title="缩小"
          :disabled="!canZoomOut"
          @click="zoomOut"
        >
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
            <path d="M5 12h14" />
          </svg>
        </button>
        <button type="button" class="icon-btn is-reset" aria-label="复位视图" title="复位" @click="resetView">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M3.5 12a8.5 8.5 0 1 0 2.8-6.3" />
            <path d="M3.5 4.5v4.8h4.8" />
          </svg>
        </button>
      </div>

      <span id="stage-hint" class="stage-hint">
        <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
          <path d="M4 12a8 8 0 1 1 2.6 5.9" />
          <path d="M4 6.5V12h5.5" />
        </svg>
        拖动旋转 · 点击雪人互动
      </span>

      <div class="stage-particles" aria-hidden="true">
        <span v-for="particle in particles" :key="particle.id" class="burst-particle" :style="particle.style">
          <svg v-if="particle.kind === 'star'" viewBox="0 0 24 24">
            <path
              fill="currentColor"
              d="M12 2.5l2.7 6.2 6.7.6-5.1 4.4 1.6 6.5L12 16.6 6.1 20.2l1.6-6.5L2.6 9.3l6.7-.6z"
            />
          </svg>
          <svg v-else viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round">
            <path d="M12 2.5v19M4.3 6.8l15.4 10.4M19.7 6.8 4.3 17.2" />
          </svg>
        </span>
      </div>
    </div>

    <div class="stage-seasons" role="group" aria-label="季节切换">
      <button
        v-for="season in seasons"
        :key="season.key"
        type="button"
        class="season-btn"
        :class="{ 'is-current': season.current }"
        :aria-pressed="season.current ? 'true' : 'false'"
        @click="selectSeason(season)"
      >
        <span class="season-dot" :class="`season-dot--${season.key}`" aria-hidden="true"></span>
        {{ season.label }}
      </button>
    </div>

    <p class="stage-toast" :class="{ 'is-visible': toast }" role="status" aria-live="polite" aria-atomic="true">{{ toast }}</p>
  </section>
</template>
