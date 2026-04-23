<template>
  <nav>
    <router-link to="/" class="nav-logo">T·O</router-link>
    <ul class="nav-links">
      <li><a href="#accueil">Home</a></li>
      <li><a href="#competences">Skills</a></li>
      <li><a href="#projets">Projects</a></li>
      <li><a href="#apropos">About</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <button class="nav-cv-btn" @click="$emit('open-cv')">View CV</button>
    <button class="hamburger" :class="{ open: mobileOpen }" @click="mobileOpen = !mobileOpen">
      <span></span><span></span><span></span>
    </button>
  </nav>

  <div class="mobile-menu" :class="{ open: mobileOpen }">
    <a href="#accueil" @click="mobileOpen = false">Home</a>
    <a href="#competences" @click="mobileOpen = false">Skills</a>
    <a href="#projets" @click="mobileOpen = false">Projects</a>
    <a href="#apropos" @click="mobileOpen = false">About</a>
    <a href="#contact" @click="mobileOpen = false">Contact</a>
    <a href="#" @click.prevent="$emit('open-cv'); mobileOpen = false">View CV</a>
  </div>
</template>

<script setup>
import { ref } from 'vue'
defineEmits(['open-cv'])
const mobileOpen = ref(false)
</script>

<style scoped>
nav { 
  position: fixed; top: 0; left: 0; right: 0; z-index: 100; padding: 0 60px; 
  display: flex; align-items: center; justify-content: space-between; height: 72px; 
  background: rgba(8,8,8,0.85); backdrop-filter: blur(24px); -webkit-backdrop-filter: blur(24px);
  border-bottom: 1px solid var(--card-border); transform: translateZ(0);
}
.nav-logo { font-family: 'Cormorant Garamond', serif; font-size: 22px; font-weight: 600; letter-spacing: 2px; color: var(--gold); text-decoration: none; }
.nav-links { display: flex; gap: 0; list-style: none; }
.nav-links a { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; color: var(--text-dim); text-decoration: none; padding: 8px 20px; transition: color .3s ease; position: relative; }
.nav-links a::after { content: ''; position: absolute; bottom: 0; left: 50%; right: 50%; height: 1px; background: var(--gold); transition: left .3s ease, right .3s ease; }
.nav-links a:hover { color: var(--gold); }
.nav-links a:hover::after { left: 20px; right: 20px; }
.nav-cv-btn { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 2px; text-transform: uppercase; border: 1px solid var(--gold-border); color: var(--gold); padding: 10px 24px; background: transparent; cursor: none; transition: all .3s ease; }
.nav-cv-btn:hover { background: var(--gold-dim); border-color: var(--gold); }

.hamburger { display: none; flex-direction: column; gap: 5px; background: none; border: none; cursor: none; padding: 8px; z-index: 101; }
.hamburger span { display: block; width: 24px; height: 1px; background: var(--gold); transition: all .3s ease; }
.hamburger.open span:nth-child(1) { transform: rotate(45deg) translate(4px,4px); }
.hamburger.open span:nth-child(2) { opacity: 0; }
.hamburger.open span:nth-child(3) { transform: rotate(-45deg) translate(4px,-4px); }

.mobile-menu { display: none; position: fixed; inset: 0; background: rgba(8,8,8,.97); z-index: 99; flex-direction: column; align-items: center; justify-content: center; gap: 40px; }
.mobile-menu.open { display: flex; }
.mobile-menu a { font-family: 'Cormorant Garamond', serif; font-size: 42px; font-weight: 300; color: var(--text); text-decoration: none; transition: color .3s; letter-spacing: 2px; }

@media (max-width: 900px) { nav { padding: 0 24px; } .nav-links, .nav-cv-btn { display: none; } .hamburger { display: flex; } }
</style>