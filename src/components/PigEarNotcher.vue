<script setup>
/**
 * PigEarNotcher — universal pig ear-notching identification system.
 *
 * Conventions (universal "1-3-9-27-81" system):
 *   - Pig's RIGHT ear = litter number
 *   - Pig's LEFT  ear = individual pig number (within the litter)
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
 * curricula. The geometry lives entirely in POSITIONS below — adjust the
 * `value` / coordinates there to match your reference diagram. The on-screen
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

// --- Notch positions (edit here to match your curriculum diagram) ----------
// p   : [x, y] point on the ear edge (SVG viewBox 0 0 200 235)
// dir : inward direction the notch is cut (need not be normalized)
// value: power-of-three worth of one notch in this position
const POSITIONS = [
  { id: 'tip',      value: 81, p: [100, 216], dir: [0, -1] },
  { id: 'topRight', value: 27, p: [132, 42],  dir: [-0.3, 1] },
  { id: 'topLeft',  value: 9,  p: [68, 42],   dir: [0.3, 1] },
  { id: 'botRight', value: 3,  p: [140, 158], dir: [-0.9, -0.35] },
  { id: 'botLeft',  value: 1,  p: [60, 158],  dir: [0.9, -0.35] },
]
const POSITIONS_DESC = [...POSITIONS].sort((a, b) => b.value - a.value)

const MAX_VALUE = POSITIONS.reduce((s, p) => s + p.value, 0) * props.maxPerPosition

const EARS = [
  { key: 'right', title: 'Right Ear', sub: 'Litter No.' },
  { key: 'left', title: 'Left Ear', sub: 'Pig No.' },
]

// Smooth shield-shaped ear, tip pointing down.
const EAR_PATH =
  'M 50 50 C 60 30, 140 30, 150 50 C 168 92, 150 172, 100 222 ' +
  'C 50 172, 32 92, 50 50 Z'

// --- State: notch counts are the single source of truth --------------------
const state = reactive({ right: {}, left: {} })

function decode(ear) {
  return POSITIONS.reduce((s, pos) => s + (state[ear][pos.id] || 0) * pos.value, 0)
}

function encode(ear, num) {
  let n = Math.max(0, Math.min(MAX_VALUE, Math.floor(num || 0)))
  const obj = {}
  for (const pos of POSITIONS_DESC) {
    const c = Math.min(props.maxPerPosition, Math.floor(n / pos.value))
    if (c) obj[pos.id] = c
    n -= c * pos.value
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
  return POSITIONS.map((pos) => {
    const count = state[ear][pos.id] || 0
    const d = norm(pos.dir)
    const t = [-d[1], d[0]]
    const polys = []
    if (count === 1) {
      polys.push(wedge(pos.p, pos.dir, 15, 36, 6))
    } else if (count >= 2) {
      const off = 17
      for (let i = 0; i < count; i++) {
        const k = i - (count - 1) / 2
        const c = [pos.p[0] + t[0] * off * k, pos.p[1] + t[1] * off * k]
        polys.push(wedge(c, pos.dir, 10, 34, 6))
      }
    }
    const labelPos = [pos.p[0] - d[0] * 17, pos.p[1] - d[1] * 17]
    return { ...pos, count, polys, labelPos }
  })
}
</script>

<template>
  <div class="pen" :class="{ 'pen--readonly': readonly }">
    <div class="pen__ears">
      <div v-for="ear in EARS" :key="ear.key" class="pen__ear">
        <header class="pen__head">
          <span class="pen__title">{{ ear.title }}</span>
          <span class="pen__sub">{{ ear.sub }}</span>
        </header>

        <svg class="pen__svg" viewBox="0 0 200 235" role="img"
             :aria-label="`${ear.title}, ${ear.sub} ${ear.key === 'right' ? litter : pig}`">
          <path class="pen__earshape" :d="EAR_PATH" />

          <g v-for="n in notchesFor(ear.key)" :key="n.id">
            <!-- notch cuts -->
            <polygon v-for="(poly, i) in n.polys" :key="i" class="pen__notch" :points="poly" />
            <!-- value guide + label -->
            <circle class="pen__dot" :cx="n.p[0]" :cy="n.p[1]" r="2.5" />
            <text class="pen__val" :x="n.labelPos[0]" :y="n.labelPos[1]"
                  text-anchor="middle" dominant-baseline="middle">{{ n.value }}</text>
            <!-- click target -->
            <circle class="pen__hit" :cx="n.p[0]" :cy="n.p[1]" r="24"
                    @click="cycle(ear.key, n.id)" />
          </g>
        </svg>

        <div class="pen__readout">
          <input class="pen__num" type="number" min="0" :max="MAX_VALUE"
                 :disabled="readonly"
                 :value="ear.key === 'right' ? litter : pig"
                 @input="ear.key === 'right' ? (litter = +$event.target.value) : (pig = +$event.target.value)" />
        </div>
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
  --pen-ear-line: #b23a6b;
  --pen-accent: #b23a6b;
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  color: #2a2a2a;
  display: inline-block;
  background: var(--pen-bg);
}
.pen__ears {
  display: flex;
  gap: 1.5rem;
  justify-content: center;
}
.pen__ear {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.pen__head {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 0.25rem;
}
.pen__title { font-weight: 700; font-size: 0.95rem; }
.pen__sub { font-size: 0.75rem; color: #777; }
.pen__svg { width: 180px; height: auto; touch-action: manipulation; }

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
.pen__val {
  fill: var(--pen-accent);
  font-size: 12px;
  font-weight: 700;
  opacity: 0.85;
  pointer-events: none;
  user-select: none;
}
.pen__hit {
  fill: transparent;
  cursor: pointer;
}
.pen--readonly .pen__hit { cursor: default; }
.pen__hit:hover { fill: var(--pen-accent); fill-opacity: 0.12; }
.pen--readonly .pen__hit:hover { fill: transparent; }

.pen__readout { margin-top: 0.4rem; }
.pen__num {
  width: 5rem;
  text-align: center;
  font-size: 1.1rem;
  font-weight: 700;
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
.pen__hint { font-size: 0.78rem; color: #555; margin: 0; max-width: 26rem; }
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
