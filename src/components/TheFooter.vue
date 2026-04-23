<template>
  <footer>
    <span class="footer-name">Tristan Oprinsen</span>
    <span class="footer-copy">© 2026 — All rights reserved</span>
  </footer>
</template>

<style scoped>
footer { padding: 40px 10vw; border-top: 1px solid var(--card-border); display: flex; align-items: center; justify-content: space-between; }
.footer-name { font-family: 'Cormorant Garamond', serif; font-size: 18px; color: var(--text-dim); }
.footer-copy { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 2px; color: var(--text-muted); }
@media (max-width: 900px) { footer { flex-direction: column; gap: 16px; text-align: center; } }
</style>