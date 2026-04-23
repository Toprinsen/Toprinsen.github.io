<template>
  <main>
    <section class="hero" id="accueil">
      <div class="hero-noise"></div>
      <div class="hero-line"></div>
      <p class="hero-index">Frontend Developer &amp; Designer</p>
      <h1 class="hero-name"><em>Tristan</em></h1>
      <h1 class="hero-surname">Oprinsen</h1>
      <div class="hero-divider"></div>
      <p class="hero-role">Full-Stack Dev &nbsp;·&nbsp; Application Design &amp; Creation</p>
      <p class="hero-desc">
        Passionné par la conception d'architectures modernes et d'expériences digitales élégantes. 
        En recherche d'une alternance de 10 mois (Suisse romande) à partir de septembre 2026.
      </p>
      <div class="hero-actions">
        <a href="#projets" class="btn-primary">View Projects</a>
        <a href="#contact" class="btn-outline">Get In Touch</a>
      </div>
      <div class="hero-scroll">
        <div class="hero-scroll-line"></div>
        <span>Scroll</span>
      </div>
    </section>

    <section id="competences">
      <div class="section-header reveal">
        <span class="section-num">01</span>
        <h2 class="section-title">Technical <em>Skills</em></h2>
        <div class="section-line"></div>
      </div>
      <div class="skills-grid reveal">
        <div class="skill-item" v-for="s in skills" :key="s.name">
          <div class="skill-top">
            <span class="skill-name">{{ s.name }}</span>
            <span class="skill-lvl">{{ s.level }}</span>
          </div>
          <p class="skill-desc">{{ s.desc }}</p>
        </div>
      </div>
    </section>

    <section id="projets">
      <div class="section-header reveal">
        <span class="section-num">02</span>
        <h2 class="section-title">Featured <em>Projects</em></h2>
        <div class="section-line"></div>
      </div>
      <div class="project-filters reveal">
        <button
          class="filter-btn"
          v-for="f in filters"
          :key="f"
          :class="{ active: activeFilter === f }"
          @click="activeFilter = f"
        >
          {{ f }}
        </button>
      </div>
      
      <transition-group name="list" tag="div" class="projects-grid">
        <ProjectCard 
          v-for="p in filteredProjects" 
          :key="p.title" 
          :project="p" 
        />
      </transition-group>
    </section>

    <section id="apropos">
      <div class="section-header reveal">
        <span class="section-num">03</span>
        <h2 class="section-title">About <em>Me</em></h2>
        <div class="section-line"></div>
      </div>
      <div class="about-grid">
        <div class="about-text reveal">
          <p>Hi, I'm Tristan — a computer science student passionate about building beautiful, functional digital products.</p>
          <p>Currently pursuing a Bachelor of Technology in Computer Science (Application Development track) at IUT Annecy-le-Vieux, I combine strong frontend instincts with solid backend capabilities.</p>
          <p>I'm a member of the USMB volleyball team — a sport that's sharpened my focus, communication and ability to perform under pressure. Outside of the court, you'll find me competing in Valorant, where high-pressure strategy and split-second decision-making come naturally.</p>
          <p>I'm currently looking for an apprenticeship (10 months block-release, starting Sept 2026) in Switzerland to bring both craft and technical rigour to real-world products.</p>
        </div>
        <div class="about-aside reveal">
          <div class="aside-block">
            <p class="aside-label">Experience</p>
            <div class="exp-item">
              <p class="exp-role">Full Stack Developer Intern</p>
              <p class="exp-company">LAPTh — Annecy-le-Vieux</p>
              <p class="exp-date">2026</p>
            </div>
            <div class="exp-item">
              <p class="exp-role">Developer &amp; Project Lead (Awarded)</p>
              <p class="exp-company">Lycée Louis Lachenal</p>
              <p class="exp-date">2023 – 2024</p>
            </div>
          </div>
          <div class="aside-block">
            <p class="aside-label">Education</p>
            <div class="edu-item">
              <p class="edu-degree">BUT Informatique — App Development</p>
              <p class="edu-school">IUT Annecy-le-Vieux · <span class="edu-year">Expected 2027</span></p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="section-header reveal">
        <span class="section-num">04</span>
        <h2 class="section-title">Get In <em>Touch</em></h2>
        <div class="section-line"></div>
      </div>
      <div class="contact-grid reveal">
        <a class="contact-item" href="mailto:tristanoprinsenlachenal@gmail.com">
          <div class="contact-icon">✉</div>
          <div>
            <p class="contact-label">Email</p>
            <p class="contact-value">tristanoprinsenlachenal@gmail.com</p>
          </div>
        </a>
        <a class="contact-item" href="tel:+33651627051">
          <div class="contact-icon">☎</div>
          <div>
            <p class="contact-label">Phone</p>
            <p class="contact-value">+33 6 51 62 70 51</p>
          </div>
        </a>
        <a class="contact-item" href="https://www.linkedin.com/in/tristan-oprinsen-14862236b/" target="_blank">
          <div class="contact-icon">in</div>
          <div>
            <p class="contact-label">LinkedIn</p>
            <p class="contact-value">Tristan Oprinsen</p>
          </div>
        </a>
        <div class="contact-item" style="cursor:default">
          <div class="contact-icon">📍</div>
          <div>
            <p class="contact-label">Location</p>
            <p class="contact-value">Thônes, Haute-Savoie, France</p>
          </div>
        </div>
      </div>
    </section>
  </main>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import ProjectCard from '../components/ProjectCard.vue'
import imgVictoire from '../assets/img/victoire.jpeg'
import imgCube from '../assets/img/cube.jpeg'
import imgCreperie from '../assets/img/creperie.png'

// Suppression des % pour une UX plus pro
const skills = ref([
  { name: 'Vue.js 3 / React', level: 'Avancé', desc: 'Reactive interfaces, Composition API, and single-file components.' },
  { name: 'Rust', level: 'Production', desc: 'Développement d\'API performantes, memory safety, implémentation backend au LAPTh.' },
  { name: 'HTML / CSS / JS', level: 'Expert', desc: 'Responsive design, modern ES6+, DOM manipulation, and frontend integration.' },
  { name: 'PostgreSQL', level: 'Avancé', desc: 'Advanced queries, indexing, performance tuning and relational design.' },
  { name: 'Laravel / PHP', level: 'Intermédiaire', desc: 'MVC architecture, Eloquent ORM, Blade templating, and RESTful APIs.' },
  { name: 'Figma / UX-UI', level: 'Avancé', desc: 'UI/UX design, prototyping, responsive interface design.' }
])

const projects = ref([
  {
    title: 'Full Stack API & Web App',
    year: '2026',
    desc: 'Conception et développement complet au LAPTh. Réalisation du maquettage UX/UI, développement d\'une API backend robuste en Rust, intégration front-end dynamique en Vue.js et conception de la DB.',
    tags: ['Rust', 'Vue.js', 'PostgreSQL', 'UX/UI'],
    cats: ['Rust', 'Vue.js', '2026'],
    icon: '⬢',
  },
  {
    title: 'Laser Precision Training System',
    year: '2023',
    desc: 'Laser-based shooting training system using Raspberry Pi and computer vision. Athletes track performance remotely via mobile app. Awarded "Prix Pierre Agostini".',
    tags: ['Raspberry Pi', 'Python', 'Computer Vision'],
    cats: ['Python', '2023'],
    link: 'https://www.lycee-louis-lachenal.fr/index.php/fr/olympiades-des-sciences-de-lingenieur-2024-concours-academique-des-eleves-de-sti2d-du-lycee',
    img: imgVictoire,
  },
  {
    title: 'Cube Bikes France — Clone',
    year: '2025',
    desc: 'Full team development of the Cube FRANCE website replica using Laravel, PostgreSQL and UML modelling. Agile workflow with Scrum sprints and Figma prototyping for UI/UX.',
    tags: ['Laravel', 'PostgreSQL', 'Figma', 'Scrum'],
    cats: ['Laravel', 'PostgreSQL', '2025'],
    img: imgCube,
  },
  {
    title: 'Les Drôles 2 Dames',
    year: '2025',
    desc: 'Built professional website with custom theme development and SEO optimisation for a local business. Scalable and maintainable architecture.',
    tags: ['WordPress', 'PHP', 'HTML/CSS', 'SEO'],
    cats: ['WordPress', 'PHP', '2025'],
    img: imgCreperie,
  },
])

const activeFilter = ref('All')

const filters = computed(() => {
  const cats = new Set(['All'])
  projects.value.forEach(p => p.cats.forEach(c => cats.add(c)))
  return Array.from(cats).sort().reverse() // Trie intelligemment (ex: 2026 en premier)
})

const filteredProjects = computed(() => {
  if (activeFilter.value === 'All') return projects.value
  return projects.value.filter(p => p.cats.includes(activeFilter.value))
})

onMounted(() => {
  const obs = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible')
        obs.unobserve(e.target) // Optimisation : on arrête d'observer une fois affiché
      }
    })
  }, { threshold: 0.12 })

  document.querySelectorAll('.reveal').forEach(el => obs.observe(el))
})
</script>

<style scoped>
/* HERO */
.hero { min-height: 100vh; display: flex; flex-direction: column; align-items: flex-start; justify-content: center; position: relative; overflow: hidden; }
.hero-noise { position: absolute; inset: 0; background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 512 512' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='.75' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E"); pointer-events: none; }
.hero-line { position: absolute; left: 0; top: 0; bottom: 0; width: 3px; background: linear-gradient(to bottom, transparent, var(--gold), transparent); opacity: .4; }
.hero-index { font-family: 'DM Mono', monospace; font-size: 11px; letter-spacing: 4px; text-transform: uppercase; color: var(--gold); margin-bottom: 32px; animation: fadeUp .8s ease both; }
.hero-name { font-family: 'Cormorant Garamond', serif; font-size: clamp(64px, 10vw, 130px); font-weight: 300; line-height: .9; color: var(--white); margin-bottom: 8px; animation: fadeUp .8s ease .1s both; }
.hero-name em { font-style: italic; color: var(--gold); }
.hero-surname { font-family: 'Cormorant Garamond', serif; font-size: clamp(64px, 10vw, 130px); font-weight: 700; line-height: .9; color: var(--white); margin-bottom: 48px; animation: fadeUp .8s ease .15s both; letter-spacing: -2px; }
.hero-divider { width: 80px; height: 1px; background: var(--gold); margin-bottom: 32px; animation: scaleX .8s ease .3s both; transform-origin: left; }
.hero-role { font-family: 'DM Mono', monospace; font-size: 13px; letter-spacing: 3px; text-transform: uppercase; color: var(--text-dim); margin-bottom: 48px; animation: fadeUp .8s ease .35s both; }
.hero-desc { max-width: 480px; font-size: 17px; line-height: 1.8; font-weight: 300; color: var(--text-dim); margin-bottom: 56px; animation: fadeUp .8s ease .4s both; }
.hero-actions { display: flex; gap: 20px; flex-wrap: wrap; animation: fadeUp .8s ease .5s both; }
.hero-scroll { position: absolute; bottom: 48px; left: 10vw; display: flex; align-items: center; gap: 16px; animation: fadeUp .8s ease .7s both; }
.hero-scroll-line { width: 60px; height: 1px; background: var(--text-muted); position: relative; overflow: hidden; }
.hero-scroll-line::after { content: ''; position: absolute; inset: 0; background: var(--gold); animation: scrollSlide 2s ease-in-out infinite; }
@keyframes scrollSlide { 0% { transform: translateX(-100%); } 100% { transform: translateX(100%); } }

/* SKILLS */
#competences { background: var(--bg2); }
.skills-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 1px; background: var(--card-border); border: 1px solid var(--card-border); }
.skill-item { background: var(--bg2); padding: 36px 32px; transition: background .3s ease; position: relative; overflow: hidden; }
.skill-item::before { content: ''; position: absolute; top: 0; left: 0; right: 0; height: 2px; background: var(--gold); transform: scaleX(0); transform-origin: left; transition: transform .4s ease; }
.skill-item:hover { background: var(--gold-dim); }
.skill-item:hover::before { transform: scaleX(1); }
.skill-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
.skill-name { font-family: 'Outfit', sans-serif; font-size: 18px; font-weight: 500; color: var(--white); }
.skill-lvl { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 1px; text-transform: uppercase; color: var(--gold); border: 1px solid var(--gold-border); padding: 4px 8px; border-radius: 4px; }
.skill-desc { font-size: 13px; color: var(--text-dim); line-height: 1.7; }
@media (max-width: 900px) { .skills-grid { grid-template-columns: 1fr; } }

/* PROJECTS */
.project-filters { display: flex; gap: 0; margin-bottom: 56px; flex-wrap: wrap; }
.filter-btn { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 3px; text-transform: uppercase; padding: 12px 28px; background: transparent; color: var(--text-dim); border: 1px solid var(--card-border); margin-right: -1px; cursor: none; transition: all .3s ease; }
.filter-btn:hover, .filter-btn.active { background: var(--gold-dim); color: var(--gold); border-color: var(--gold-border); z-index: 1; }
.projects-grid { display: grid; gap: 2px; grid-template-columns: repeat(2, 1fr); position: relative; }
@media (max-width: 900px) { .projects-grid { grid-template-columns: 1fr; } }

/* Animations de transition Vue.js (Le fix pour le filtrage) */
.list-enter-active, .list-leave-active { transition: all 0.5s ease; }
.list-enter-from, .list-leave-to { opacity: 0; transform: translateY(20px); }
.list-leave-active { position: absolute; width: 100%; }

/* ABOUT */
#apropos { background: var(--bg2); }
.about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 100px; align-items: start; }
.about-text p { font-size: 17px; font-weight: 300; color: var(--text-dim); line-height: 1.9; margin-bottom: 24px; }
.about-text p:first-child { font-family: 'Cormorant Garamond', serif; font-size: 24px; font-weight: 400; color: var(--text); line-height: 1.6; }
.about-aside { display: flex; flex-direction: column; gap: 48px; }
.aside-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--gold); margin-bottom: 20px; display: flex; align-items: center; gap: 12px; }
.aside-label::after { content: ''; flex: 1; height: 1px; background: var(--card-border); }
.exp-item { margin-bottom: 28px; }
.exp-role { font-size: 16px; font-weight: 600; color: var(--white); margin-bottom: 4px; }
.exp-company { font-size: 13px; color: var(--gold); margin-bottom: 6px; font-family: 'DM Mono', monospace; letter-spacing: 1px; }
.exp-date { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--text-muted); }
.edu-item { margin-bottom: 20px; }
.edu-degree { font-size: 15px; font-weight: 500; color: var(--white); margin-bottom: 4px; }
.edu-school { font-size: 13px; color: var(--text-dim); }
.edu-year { font-family: 'DM Mono', monospace; font-size: 11px; color: var(--gold); }
@media (max-width: 900px) { .about-grid { grid-template-columns: 1fr; gap: 56px; } }

/* CONTACT */
.contact-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2px; }
.contact-item { background: var(--card-bg); border: 1px solid var(--card-border); padding: 40px; display: flex; align-items: center; gap: 24px; transition: all .3s ease; text-decoration: none; }
.contact-item:hover { background: var(--gold-dim); border-color: var(--gold-border); }
.contact-icon { font-size: 24px; width: 56px; height: 56px; border: 1px solid var(--card-border); display: flex; align-items: center; justify-content: center; flex-shrink: 0; color: var(--gold); }
.contact-label { font-family: 'DM Mono', monospace; font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--text-muted); margin-bottom: 8px; }
.contact-value { font-size: 16px; font-weight: 500; color: var(--white); }
@media (max-width: 900px) { .contact-grid { grid-template-columns: 1fr; } }
</style>