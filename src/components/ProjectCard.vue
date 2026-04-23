<template>
  <div class="project-card">
    <div class="project-img-wrap">
      <img v-if="project.img" :src="project.img" :alt="project.title" class="project-img" />
      <div v-else class="project-img-placeholder">{{ project.icon }}</div>
      <div class="project-overlay"></div>
      <span class="project-year">{{ project.year }}</span>
    </div>
    <div class="project-body">
      <h3 class="project-title">{{ project.title }}</h3>
      <p class="project-desc">{{ project.desc }}</p>
      <div class="project-tags">
        <span class="tag" v-for="t in project.tags" :key="t">{{ t }}</span>
      </div>
      <a v-if="project.link" :href="project.link" target="_blank" class="project-link">See more</a>
    </div>
  </div>
</template>

<script setup>
defineProps({
  project: { type: Object, required: true }
})
</script>

<style scoped>
.project-card { background: var(--card-bg); border: 1px solid var(--card-border); overflow: hidden; position: relative; transition: all .4s ease; }
.project-card:hover { border-color: var(--gold-border); }
.project-card:hover .project-overlay { opacity: 1; }
.project-card:hover .project-img { transform: scale(1.04); }
.project-img-wrap { height: 260px; overflow: hidden; position: relative; background: #111; }
.project-img { width: 100%; height: 100%; object-fit: cover; transition: transform .6s ease; filter: saturate(.6) brightness(.7); }
.project-img-placeholder { width: 100%; height: 100%; display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, #111 0%, #1a1a14 100%); font-family: 'Cormorant Garamond', serif; font-size: 48px; color: var(--gold-border); font-style: italic; }
.project-overlay { position: absolute; inset: 0; background: rgba(201,168,76,0.08); opacity: 0; transition: opacity .4s ease; }
.project-year { position: absolute; top: 20px; right: 20px; font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 2px; color: var(--gold); background: rgba(8,8,8,.8); padding: 6px 12px; }
.project-body { padding: 32px; }
.project-title { font-family: 'Cormorant Garamond', serif; font-size: 26px; font-weight: 600; color: var(--white); margin-bottom: 12px; line-height: 1.2; }
.project-desc { font-size: 14px; color: var(--text-dim); line-height: 1.75; margin-bottom: 24px; }
.project-tags { display: flex; flex-wrap: wrap; gap: 8px; margin-bottom: 24px; }
.tag { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 2px; text-transform: uppercase; padding: 5px 14px; border: 1px solid var(--gold-border); color: var(--gold); }
.project-link { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--text-dim); text-decoration: none; display: inline-flex; align-items: center; gap: 8px; transition: color .3s; }
.project-link:hover { color: var(--gold); }
.project-link::after { content: '→'; transition: transform .3s; }
.project-link:hover::after { transform: translateX(4px); }
</style>