<template>
  <TheCursor />
  
  <TheNavbar @open-cv="showCV = true" />

  <RouterView />

  <TheFooter />

  <div class="modal-backdrop" v-if="showCV" @click.self="showCV = false">
    <div class="modal-box">
      <div class="modal-header">
        <span class="modal-title">Curriculum Vitæ</span>
        <button class="modal-close" @click="showCV = false">×</button>
      </div>
      <div class="modal-body">
        <iframe src="/cv.pdf"></iframe>
      </div>
      <div class="modal-footer">
        <a href="/cv.pdf" download class="btn-primary">Download CV</a>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, watch } from 'vue'
import { RouterView } from 'vue-router'
import TheCursor from './components/TheCursor.vue'
import TheNavbar from './components/TheNavbar.vue'
import TheFooter from './components/TheFooter.vue'

const showCV = ref(false)

// Watcher pour gérer le curseur quand la modale est ouverte
// Cela permet de réactiver le curseur système pour l'iframe du PDF
watch(showCV, (isOpen) => {
  if (isOpen) {
    document.body.classList.add('modal-open')
  } else {
    document.body.classList.remove('modal-open')
  }
})

// Fermeture de la modale avec la touche Échap
const handleEscape = (e) => { 
  if (e.key === 'Escape') showCV.value = false 
}

onMounted(() => window.addEventListener('keydown', handleEscape))
onUnmounted(() => {
  window.removeEventListener('keydown', handleEscape)
  document.body.classList.remove('modal-open') // Nettoyage au cas où
})
</script>

<style scoped>
/* Styles de la modale (isolés dans App.vue car c'est un élément global) */
.modal-backdrop { 
  position: fixed; 
  inset: 0; 
  z-index: 200; 
  background: rgba(0,0,0,0.92); 
  display: flex; 
  align-items: center; 
  justify-content: center; 
  animation: fadeIn 0.3s ease; 
}

.modal-box { 
  width: 90vw; 
  max-width: 900px; 
  background: #0f0f0f; 
  border: 1px solid var(--gold-border); 
  display: flex; 
  flex-direction: column; 
  max-height: 90vh; 
}

.modal-header { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  padding: 24px 32px; 
  border-bottom: 1px solid var(--card-border); 
}

.modal-title { 
  font-family: 'Cormorant Garamond', serif; 
  font-size: 22px; 
  color: var(--white); 
}

.modal-close { 
  background: none; 
  border: 1px solid var(--card-border); 
  color: var(--text-dim); 
  width: 36px; 
  height: 36px; 
  display: flex; 
  align-items: center; 
  justify-content: center; 
  cursor: pointer; /* Curseur normal pour la modale */
  font-size: 18px; 
  transition: all 0.3s; 
}

.modal-close:hover { 
  border-color: var(--gold-border); 
  color: var(--gold); 
}

.modal-body { 
  flex: 1; 
  overflow: auto; 
  background: #1a1a1a;
}

.modal-body iframe { 
  width: 100%; 
  height: 75vh; 
  border: none; 
  display: block; 
}

.modal-footer { 
  padding: 20px 32px; 
  border-top: 1px solid var(--card-border); 
  display: flex; 
  justify-content: flex-end; 
}

@keyframes fadeIn { 
  from { opacity: 0; } 
  to { opacity: 1; } 
}

/* On s'assure que le bouton download utilise aussi un curseur normal en modale */
:global(.modal-open) .btn-primary {
  cursor: pointer !important;
}
</style>