# pig-ear-notching

A portable **Vue 3** component for the universal pig **ear-notching** identification
system — the standard way to mark litter and individual pig numbers by cutting
notches into a pig's ears.

The component is `src/components/PigEarNotcher.vue`. Everything else in this repo
is just a dev playground to develop it in.

## The system

- **Right ear** → litter number
- **Left ear** → individual pig number (within the litter)
- Each notch position is worth a **power of three**: `1, 3, 9, 27, 81`.
- Up to **2 notches** per position by default, so each ear reads as a base-3
  number (the notch count at `3^k` is digit `k`).
- Default max per ear = `2 × (1+3+9+27+81)` = **242**.

> Which physical corner carries which value varies slightly between curricula.
> All the geometry lives in the `POSITIONS` array at the top of the component —
> edit `value`/coordinates there to match your reference diagram. On-screen value
> labels keep it self-documenting either way.

## Usage

```vue
<script setup>
import { ref } from 'vue'
import PigEarNotcher from './components/PigEarNotcher.vue'

const litter = ref(14)
const pig = ref(5)
</script>

<template>
  <PigEarNotcher v-model:litter="litter" v-model:pig="pig" />
</template>
```

Click a notch position to cycle its count, or type into the number fields —
binding is two-way in both directions.

### Props

| Prop             | Type    | Default | Description                              |
| ---------------- | ------- | ------- | ---------------------------------------- |
| `litter`         | Number  | `0`     | Litter number (right ear). `v-model:litter` |
| `pig`            | Number  | `0`     | Pig number (left ear). `v-model:pig`     |
| `maxPerPosition` | Number  | `2`     | Max notches allowed per position         |
| `readonly`       | Boolean | `false` | Disable clicking/typing (display only)   |

### Events

- `update:litter` — emitted with the new litter number
- `update:pig` — emitted with the new pig number

### Styling

Scoped CSS only, no asset or library deps. Override the CSS custom properties on
the root to theme it:

```css
.pen {
  --pen-bg: #fff;          /* must match the host background for clean cuts */
  --pen-ear: #f4c2c2;
  --pen-ear-line: #b23a6b;
  --pen-accent: #b23a6b;
}
```

## Dev

```bash
npm install
npm run dev
```

## Porting into another project

Copy `src/components/PigEarNotcher.vue` into your project. It only needs Vue 3
(`<script setup>`). Set `--pen-bg` to your host background color so the notch
cuts blend in.
