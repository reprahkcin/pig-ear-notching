<script setup>
import { ref } from 'vue'
import PigEarNotcher from './components/PigEarNotcher.vue'

const litter = ref(14)
const pig = ref(5)
</script>

<template>
  <main class="demo">
    <h1>Pig Ear Notcher</h1>
    <p class="demo__lead">
      Click the notch positions on each ear, or type the numbers below. The
      component stays in sync both ways.
    </p>

    <PigEarNotcher v-model:litter="litter" v-model:pig="pig" />

    <pre class="demo__state">litter = {{ litter }}   pig = {{ pig }}</pre>
  </main>
</template>

<style>
body { margin: 0; background: #fafafa; }
.demo {
  font-family: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  max-width: 640px;
  margin: 2rem auto;
  padding: 1.5rem;
  text-align: center;
  color: #222;
}
.demo h1 { margin-top: 0; }
.demo__lead { color: #555; }
.demo__state {
  margin-top: 1.5rem;
  background: #f0f0f0;
  border-radius: 8px;
  padding: 0.75rem;
  font-size: 1rem;
}
</style>
