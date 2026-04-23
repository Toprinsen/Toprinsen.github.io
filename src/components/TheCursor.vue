<template>
  <div class="cursor-dot" :class="{ 'hover-active': isHovering }" :style="{ left: cx + 'px', top: cy + 'px' }"></div>
  <div class="cursor-ring" :class="{ 'hover-active': isHovering }" :style="{ left: cx + 'px', top: cy + 'px' }"></div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const cx = ref(0)
const cy = ref(0)
const isHovering = ref(false)

const updateCursor = (e) => {
  cx.value = e.clientX
  cy.value = e.clientY
  // On vérifie si la souris survole un lien ou un bouton
  isHovering.value = e.target.closest('a, button, .filter-btn') !== null
}

onMounted(() => window.addEventListener('mousemove', updateCursor))
onUnmounted(() => window.removeEventListener('mousemove', updateCursor))
</script>

<style scoped>
.cursor-dot { width: 8px; height: 8px; background: var(--gold); border-radius: 50%; position: fixed; transform: translate(-50%,-50%); transition: width .2s, height .2s, background .2s; pointer-events: none; z-index: 9999; }
.cursor-ring { width: 36px; height: 36px; border: 1px solid rgba(201,168,76,0.5); border-radius: 50%; position: fixed; transform: translate(-50%,-50%); transition: all .12s cubic-bezier(.4,0,.2,1); pointer-events: none; z-index: 9998; }

/* Les nouvelles classes sécurisées */
.cursor-dot.hover-active { width: 14px; height: 14px; }
.cursor-ring.hover-active { width: 54px; height: 54px; border-color: var(--gold); }

@media (max-width: 900px) { .cursor-dot, .cursor-ring { display: none; } }
</style>