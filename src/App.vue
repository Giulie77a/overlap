<script setup lang="ts">
import { ref } from 'vue'
import OverlapPlanner from './components/OverlapPlanner.vue'
import OverlapWeeks from './components/OverlapWeeks.vue'
import { provideOverlap } from './useOverlap'

provideOverlap()
const wireframe = ref(false)
function toggle() {
  wireframe.value = !wireframe.value
  document.documentElement.toggleAttribute('data-wireframe', wireframe.value)
}
</script>

<template>
  <header class="wrap head">
    <h1>Overlap</h1>
    <button type="button" role="switch" :aria-checked="wireframe" @click="toggle">Wireframe view: {{ wireframe ? 'on' : 'off' }}</button>
  </header>
  <main>
    <OverlapPlanner />
    <OverlapWeeks class="weeks" />
  </main>
  <footer class="wrap">A self-initiated concept project, 2026. The people in it are invented.</footer>
</template>

<style scoped>
.head { display: flex; justify-content: space-between; align-items: center; padding-block: 0.9rem; }
h1 { font: 800 1.8rem/1 var(--display); font-variation-settings: 'wdth' 80; }
button { min-height: 2.75rem; padding: 0 1.1rem; border-radius: 99px; box-shadow: inset 0 0 0 1.5px var(--ink); font-weight: 550; }
.weeks { margin-top: var(--gap-section); }
footer { padding-block: 5rem 2rem; }
</style>
