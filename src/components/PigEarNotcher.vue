<script setup>
/**
 * PigEarNotcher — universal pig ear-notching identification system.
 *
 * Front view of the pig's head with both ears outstretched to the sides:
 *   - Pig's RIGHT ear = litter number   → drawn on the VIEWER'S LEFT
 *   - Pig's LEFT  ear = pig number      → drawn on the VIEWER'S RIGHT
 *   - Each notch position is worth a power of three (1, 3, 9, 27, 81).
 *   - Up to `maxPerPosition` notches per position (default 2), so each ear
 *     reads as a base-3 number: notch count at 3^k is digit k.
 *   - Max value per ear with the default cap of 2 = 2*(1+3+9+27+81) = 242.
 *
 * Two-way: click a position to cycle its notch count, or drive it from the
 * outside with `v-model:litter` / `v-model:pig`.
 *
 * Portability: single self-contained SFC, scoped CSS, inline SVG, zero asset
 * or library deps beyond Vue 3. Drop the file into any Vue 3 project.
 *
 *   <PigEarNotcher v-model:litter="litter" v-model:pig="pig" />
 *
 * NOTE: which physical corner carries which value varies slightly between
 * curricula. All geometry lives in NOTCH_VALUES + GEOMETRY below — edit the
 * values/coordinates there to match your reference diagram. The on-screen
 * value labels keep it self-documenting regardless.
 */
import { reactive, computed, watch } from 'vue'

const props = defineProps({
  litter: { type: Number, default: 0 },
  pig: { type: Number, default: 0 },
  maxPerPosition: { type: Number, default: 2 },
  readonly: { type: Boolean, default: false },
})

const emit = defineEmits(['update:litter', 'update:pig'])

// --- Notch values (powers of three) ----------------------------------------
const NOTCH_VALUES = [
  { id: 'tip', value: 81 },
  { id: 'topOuter', value: 27 },
  { id: 'topInner', value: 9 },
  { id: 'botOuter', value: 3 },
  { id: 'botInner', value: 1 },
]
const NOTCH_DESC = [...NOTCH_VALUES].sort((a, b) => b.value - a.value)
const MAX_VALUE = NOTCH_VALUES.reduce((s, n) => s + n.value, 0) * props.maxPerPosition

// --- Per-ear geometry, absolute coords in the combined viewBox (0 0 620 380)
// p   : [x, y] point on the ear edge
// dir : inward direction the notch is cut (need not be normalized)
const GEOMETRY = {
  // Pig's right ear → viewer's LEFT, tip pointing left.
  right: {
    path: 'M 215 112 C 140 92, 80 110, 58 142 C 85 180, 165 196, 216 182 Z',
    points: {
      tip: { p: [66, 142], dir: [1, 0] },
      topOuter: { p: [112, 108], dir: [0.2, 1] },
      topInner: { p: [182, 110], dir: [0, 1] },
      botOuter: { p: [116, 187], dir: [0.2, -1] },
      botInner: { p: [188, 183], dir: [0, -1] },
    },
  },
  // Pig's left ear → viewer's RIGHT, tip pointing right (mirror of above).
  left: {
    path: 'M 405 112 C 480 92, 540 110, 562 142 C 535 180, 455 196, 404 182 Z',
    points: {
      tip: { p: [554, 142], dir: [-1, 0] },
      topOuter: { p: [508, 108], dir: [-0.2, 1] },
      topInner: { p: [438, 110], dir: [0, 1] },
      botOuter: { p: [504, 187], dir: [-0.2, -1] },
      botInner: { p: [432, 183], dir: [0, -1] },
    },
  },
}

const EARS = [
  { key: 'right', title: 'Right Ear', sub: 'Litter No.' },
  { key: 'left', title: 'Left Ear', sub: 'Pig No.' },
]

// --- State: notch counts are the single source of truth --------------------
const state = reactive({ right: {}, left: {} })

function decode(ear) {
  return NOTCH_VALUES.reduce((s, n) => s + (state[ear][n.id] || 0) * n.value, 0)
}

function encode(ear, num) {
  let n = Math.max(0, Math.min(MAX_VALUE, Math.floor(num || 0)))
  const obj = {}
  for (const nv of NOTCH_DESC) {
    const c = Math.min(props.maxPerPosition, Math.floor(n / nv.value))
    if (c) obj[nv.id] = c
    n -= c * nv.value
  }
  state[ear] = obj
}

// Keep internal state in sync when the host changes the numbers.
watch(() => props.litter, (v) => { if ((v || 0) !== decode('right')) encode('right', v) }, { immediate: true })
watch(() => props.pig, (v) => { if ((v || 0) !== decode('left')) encode('left', v) }, { immediate: true })

const litter = computed({
  get: () => decode('right'),
  set: (v) => { encode('right', v); emit('update:litter', decode('right')) },
})
const pig = computed({
  get: () => decode('left'),
  set: (v) => { encode('left', v); emit('update:pig', decode('left')) },
})

function cycle(ear, posId) {
  if (props.readonly) return
  const cur = state[ear][posId] || 0
  const next = (cur + 1) % (props.maxPerPosition + 1)
  const obj = { ...state[ear] }
  if (next) obj[posId] = next
  else delete obj[posId]
  state[ear] = obj
  emit('update:litter', decode('right'))
  emit('update:pig', decode('left'))
}

function reset() {
  if (props.readonly) return
  state.right = {}
  state.left = {}
  emit('update:litter', 0)
  emit('update:pig', 0)
}

// --- Geometry helpers ------------------------------------------------------
function norm([x, y]) {
  const m = Math.hypot(x, y) || 1
  return [x / m, y / m]
}

// Triangle "cut" polygon: base straddles the edge, apex points inward.
function wedge(p, dir, halfW, depth, outset) {
  const d = norm(dir)
  const t = [-d[1], d[0]] // tangent along the edge
  const apex = [p[0] + d[0] * depth, p[1] + d[1] * depth]
  const b1 = [p[0] + t[0] * halfW - d[0] * outset, p[1] + t[1] * halfW - d[1] * outset]
  const b2 = [p[0] - t[0] * halfW - d[0] * outset, p[1] - t[1] * halfW - d[1] * outset]
  return [b1, apex, b2].map((q) => q.map((n) => n.toFixed(1)).join(',')).join(' ')
}

// Render data for one ear: counts, wedge polygons, label position.
function notchesFor(ear) {
  const geo = GEOMETRY[ear]
  return NOTCH_VALUES.map((nv) => {
    const pt = geo.points[nv.id]
    const count = state[ear][nv.id] || 0
    const d = norm(pt.dir)
    const t = [-d[1], d[0]]
    const polys = []
    if (count === 1) {
      polys.push(wedge(pt.p, pt.dir, 15, 34, 6))
    } else if (count >= 2) {
      const off = 16
      for (let i = 0; i < count; i++) {
        const k = i - (count - 1) / 2
        const c = [pt.p[0] + t[0] * off * k, pt.p[1] + t[1] * off * k]
        polys.push(wedge(c, pt.dir, 9, 32, 6))
      }
    }
    const labelPos = [pt.p[0] - d[0] * 16, pt.p[1] - d[1] * 16]
    return { id: nv.id, value: nv.value, p: pt.p, count, polys, labelPos }
  })
}
</script>

<template>
  <div class="pen" :class="{ 'pen--readonly': readonly }">
    <svg class="pen__svg" viewBox="0 0 620 380" role="img"
         :aria-label="`Pig head front view. Litter number ${litter}, pig number ${pig}.`">
      <!-- Head (front view) -->
      <path class="pen__face"
            d="M 200 135 C 195 95, 425 95, 420 135 C 450 210, 385 315, 310 335 C 235 315, 170 210, 200 135 Z" />
      <ellipse class="pen__snout" cx="310" cy="278" rx="46" ry="33" />
      <ellipse class="pen__nostril" cx="293" cy="278" rx="6" ry="12" />
      <ellipse class="pen__nostril" cx="327" cy="278" rx="6" ry="12" />
      <ellipse class="pen__eye" cx="258" cy="190" rx="11" ry="13" />
      <ellipse class="pen__eye" cx="362" cy="190" rx="11" ry="13" />

      <!-- Ears + notches -->
      <g v-for="ear in EARS" :key="ear.key">
        <path class="pen__earshape" :d="GEOMETRY[ear.key].path" />
        <g v-for="n in notchesFor(ear.key)" :key="n.id">
          <polygon v-for="(poly, i) in n.polys" :key="i" class="pen__notch" :points="poly" />
          <circle class="pen__dot" :cx="n.p[0]" :cy="n.p[1]" r="2.5" />
          <text class="pen__valtext" :x="n.labelPos[0]" :y="n.labelPos[1]"
                text-anchor="middle" dominant-baseline="middle">{{ n.value }}</text>
          <circle class="pen__hit" :cx="n.p[0]" :cy="n.p[1]" r="22"
                  @click="cycle(ear.key, n.id)" />
        </g>
      </g>
    </svg>

    <div class="pen__readouts">
      <div v-for="ear in EARS" :key="ear.key" class="pen__readout">
        <span class="pen__title">{{ ear.title }}</span>
        <span class="pen__sub">{{ ear.sub }}</span>
        <input class="pen__num" type="number" min="0" :max="MAX_VALUE"
               :disabled="readonly"
               :value="ear.key === 'right' ? litter : pig"
               @input="ear.key === 'right' ? (litter = +$event.target.value) : (pig = +$event.target.value)" />
      </div>
    </div>

    <footer class="pen__foot">
      <p class="pen__hint">
        Positions are worth <strong>1, 3, 9, 27, 81</strong>. Click a spot to add a notch
        (up to {{ maxPerPosition }}); right ear = litter, left ear = pig.
      </p>
      <button v-if="!readonly" class="pen__reset" type="button" @click="reset">Reset</button>
    </footer>
  </div>
</template>

<style scoped>
.pen {
  --pen-bg: #ffffff;
  --pen-ear: #f4c2c2;
  --pen-face: #f8d3d3;
  --pen-snout: #eab4ba;
  --pen-ear-line: #b23a6b;
  --pen-accent: #b23a6b;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  color: #2a2a2a;
  display: inline-block;
  background: var(--pen-bg);
  max-width: 100%;
}
.pen__svg { display: block; width: 520px; max-width: 100%; height: auto; touch-action: manipulation; }

.pen__face { fill: var(--pen-face); stroke: var(--pen-ear-line); stroke-width: 2.5; stroke-linejoin: round; }
.pen__snout { fill: var(--pen-snout); stroke: var(--pen-ear-line); stroke-width: 2; }
.pen__nostril { fill: var(--pen-ear-line); }
.pen__eye { fill: #3a2b2b; }

.pen__earshape {
  fill: var(--pen-ear);
  stroke: var(--pen-ear-line);
  stroke-width: 2.5;
  stroke-linejoin: round;
}
.pen__notch {
  fill: var(--pen-bg);
  stroke: var(--pen-ear-line);
  stroke-width: 2.5;
  stroke-linejoin: round;
}
.pen__dot { fill: var(--pen-ear-line); opacity: 0.45; }
.pen__valtext {
  fill: var(--pen-accent);
  font-size: 13px;
  font-weight: 700;
  opacity: 0.85;
  pointer-events: none;
  user-select: none;
}
.pen__hit { fill: transparent; cursor: pointer; }
.pen--readonly .pen__hit { cursor: default; }
.pen__hit:hover { fill: var(--pen-accent); fill-opacity: 0.12; }
.pen--readonly .pen__hit:hover { fill: transparent; }

.pen__readouts {
  display: flex;
  justify-content: space-between;
  gap: 2rem;
  margin-top: 0.25rem;
  padding: 0 1.5rem;
}
.pen__readout { display: flex; flex-direction: column; align-items: center; }
.pen__title { font-weight: 700; font-size: 0.95rem; }
.pen__sub { font-size: 0.75rem; color: #777; }
.pen__num {
  width: 5rem;
  text-align: center;
  font-size: 1.1rem;
  font-weight: 700;
  margin-top: 0.25rem;
  padding: 0.25rem;
  border: 1px solid #ccc;
  border-radius: 6px;
}

.pen__foot {
  margin-top: 0.75rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  flex-wrap: wrap;
}
.pen__hint { font-size: 0.78rem; color: #555; margin: 0; max-width: 30rem; text-align: center; }
.pen__reset {
  border: 1px solid var(--pen-accent);
  background: transparent;
  color: var(--pen-accent);
  border-radius: 6px;
  padding: 0.3rem 0.8rem;
  font-weight: 600;
  cursor: pointer;
}
.pen__reset:hover { background: var(--pen-accent); color: #fff; }
</style>
