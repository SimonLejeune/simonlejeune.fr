<template>
  <section id="hero" class="hero">
    <div class="hero-bg-grid" />
    <div class="hero-bg-orb hero-orb-1" />
    <div class="hero-bg-orb hero-orb-2" />

    <div class="container hero-inner">
      <!-- Left: main content -->
      <div class="hero-content">
        <div class="hero-badge fade-up">
          <span class="badge-dot" />
          Disponible pour de nouvelles missions
        </div>

        <h1 class="hero-title fade-up">
          <span class="hero-title-line">Simon</span>
          <span class="hero-title-line hero-title-accent">Lejeune</span>
        </h1>

        <p class="hero-subtitle fade-up">
          Parti du développement mobile — Swift, puis Flutter — je me suis tourné
          vers le frontend web avec Vue.js. Curieux, bricoleur, toujours partant
          pour un nouveau projet ou une techno à explorer.
        </p>

        <div class="hero-cta fade-up">
          <a href="#projects" class="cta-primary" @click.prevent="scrollTo('projects')">
            Voir mes projets
            <i class="pi pi-arrow-right" />
          </a>
          <a href="#contact" class="cta-ghost" @click.prevent="scrollTo('contact')">
            Me contacter
          </a>
        </div>

        <div class="hero-socials fade-up">
          <a
            v-for="link in links"
            :key="link.label"
            :href="link.url"
            target="_blank"
            rel="noopener"
            class="hero-social-link"
          >
            <i :class="link.icon" />
            {{ link.label }}
          </a>
        </div>
      </div>

      <!-- Right: visual bento panel -->
      <div class="hero-visual fade-up">
        <!-- Avatar card -->
        <div class="vis-card vis-card-avatar">
          <div class="vis-avatar">
            <span>SL</span>
          </div>
          <div class="vis-identity">
            <span class="vis-name">Simon Lejeune</span>
            <span class="vis-role">Développeur Frontend</span>
            <span class="vis-location">
              <i class="pi pi-map-marker" /> Lille, France
            </span>
          </div>
        </div>

        <!-- Stack card -->
        <div class="vis-card vis-card-stack">
          <span class="vis-card-label">Stack principale</span>
          <div class="vis-stack-grid">
            <div v-for="tech in primaryStack" :key="tech.name" class="vis-tech-pill" :style="{ '--pill-color': tech.color }">
              <i :class="tech.icon" />
              {{ tech.name }}
            </div>
          </div>
        </div>

        <!-- Stats row -->
        <div class="vis-stats-row">
          <div class="vis-stat">
            <span class="vis-stat-num">4+</span>
            <span class="vis-stat-label">ans d'XP</span>
          </div>
          <div class="vis-stat-divider" />
          <div class="vis-stat">
            <span class="vis-stat-num">10+</span>
            <span class="vis-stat-label">projets</span>
          </div>
          <div class="vis-stat-divider" />
          <div class="vis-stat">
            <span class="vis-stat-num">2</span>
            <span class="vis-stat-label">clients ESN</span>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const primaryStack = [
  { name: 'Vue.js', icon: 'pi pi-desktop', color: 'rgba(66, 184, 131, 0.15)' },
  { name: 'TypeScript', icon: 'pi pi-code', color: 'rgba(49, 120, 198, 0.15)' },
  { name: 'Flutter', icon: 'pi pi-mobile', color: 'rgba(100, 181, 246, 0.15)' },
  { name: 'Swift', icon: 'pi pi-apple', color: 'rgba(251, 146, 60, 0.15)' },
]

const links = [
  { label: 'GitHub', icon: 'pi pi-github', url: 'https://github.com/simonlejeune' },
  { label: 'LinkedIn', icon: 'pi pi-linkedin', url: 'https://www.linkedin.com/in/simon-lejeune/' },
]

function scrollTo(id: string) {
  const el = document.getElementById(id)
  if (el) {
    const top = el.getBoundingClientRect().top + window.scrollY - 80
    window.scrollTo({ top, behavior: 'smooth' })
  }
}

onMounted(() => {
  const els = document.querySelectorAll('#hero .fade-up')
  els.forEach((el, i) => {
    setTimeout(() => el.classList.add('visible'), 80 + i * 130)
  })
})
</script>

<style scoped>
/* ── Layout ── */
.hero {
  min-height: 100svh;
  display: flex;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding: 8rem 0 4rem;
}

.hero-inner {
  position: relative;
  z-index: 1;
  display: grid;
  grid-template-columns: 1fr 420px;
  gap: 5rem;
  align-items: center;
}

/* ── Backgrounds ── */
.hero-bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(var(--grid-color) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid-color) 1px, transparent 1px);
  background-size: 56px 56px;
  mask-image: radial-gradient(ellipse 70% 60% at 50% 50%, black 40%, transparent 100%);
  pointer-events: none;
}

.hero-bg-orb {
  position: absolute;
  border-radius: 50%;
  filter: blur(80px);
  pointer-events: none;
}

.hero-orb-1 {
  width: 600px;
  height: 400px;
  top: -10%;
  left: -5%;
  background: radial-gradient(ellipse at center, rgba(124, 106, 247, 0.12) 0%, transparent 70%);
}

.hero-orb-2 {
  width: 400px;
  height: 300px;
  bottom: 0;
  right: 10%;
  background: radial-gradient(ellipse at center, rgba(251, 146, 60, 0.08) 0%, transparent 70%);
}

/* ── Left content ── */
.hero-content {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.3rem 0.85rem 0.3rem 0.5rem;
  border-radius: 999px;
  border: 1px solid rgba(74, 222, 128, 0.25);
  background: rgba(74, 222, 128, 0.06);
  font-size: 0.75rem;
  font-weight: 500;
  color: var(--accent-green);
  margin-bottom: 2rem;
}

.badge-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--accent-green);
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.7);
  animation: pulse 2s infinite;
  flex-shrink: 0;
}

@keyframes pulse {
  0%, 100% { opacity: 1; transform: scale(1); }
  50% { opacity: 0.5; transform: scale(0.85); }
}

.hero-title {
  display: flex;
  flex-direction: column;
  font-size: clamp(3.8rem, 9vw, 7rem);
  font-weight: 900;
  line-height: 0.95;
  letter-spacing: -0.04em;
  margin-bottom: 1.5rem;
}

.hero-title-line {
  display: block;
}

.hero-title-accent {
  background: var(--gradient-accent);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-subtitle {
  font-size: clamp(0.95rem, 1.8vw, 1.1rem);
  color: var(--text-secondary);
  max-width: 480px;
  line-height: 1.75;
  margin-bottom: 2.5rem;
}

.hero-cta {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  flex-wrap: wrap;
  margin-bottom: 2.5rem;
}

.cta-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.8rem 1.6rem;
  border-radius: 12px;
  background: var(--gradient-accent);
  color: #fff;
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
  box-shadow: 0 4px 24px rgba(124, 106, 247, 0.35);
  transition: transform 0.2s ease, box-shadow 0.2s ease, opacity 0.2s ease;
}

.cta-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 32px rgba(124, 106, 247, 0.45);
}

.cta-primary .pi {
  font-size: 0.8rem;
  transition: transform 0.2s ease;
}

.cta-primary:hover .pi {
  transform: translateX(3px);
}

.cta-ghost {
  display: inline-flex;
  align-items: center;
  padding: 0.8rem 1.6rem;
  border-radius: 12px;
  border: 1px solid var(--border-bright);
  color: var(--text-secondary);
  font-size: 0.9rem;
  font-weight: 500;
  text-decoration: none;
  transition: border-color 0.2s ease, color 0.2s ease, background 0.2s ease;
}

.cta-ghost:hover {
  border-color: var(--accent);
  color: var(--text-primary);
  background: var(--accent-glow);
}

.hero-socials {
  display: flex;
  gap: 1.25rem;
}

.hero-social-link {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.8rem;
  color: var(--text-muted);
  text-decoration: none;
  transition: color 0.2s ease;
}

.hero-social-link:hover {
  color: var(--text-primary);
}

.hero-social-link .pi {
  font-size: 0.95rem;
}

/* ── Right visual panel ── */
.hero-visual {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.vis-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 18px;
  padding: 1.25rem;
  position: relative;
  overflow: hidden;
  transition: border-color 0.25s ease;
}

.vis-card:hover {
  border-color: var(--border-bright);
}

/* Avatar card */
.vis-card-avatar {
  display: flex;
  align-items: center;
  gap: 1rem;
}

.vis-avatar {
  width: 54px;
  height: 54px;
  border-radius: 14px;
  background: var(--gradient-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
  font-weight: 800;
  color: #fff;
  flex-shrink: 0;
  box-shadow: 0 4px 16px rgba(124, 106, 247, 0.3);
}

.vis-identity {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.vis-name {
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--text-primary);
}

.vis-role {
  font-size: 0.78rem;
  color: var(--accent-light);
  font-weight: 500;
}

.vis-location {
  display: flex;
  align-items: center;
  gap: 0.3rem;
  font-size: 0.72rem;
  color: var(--text-muted);
}

.vis-location .pi {
  font-size: 0.65rem;
}

/* Stack card */
.vis-card-stack {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.vis-card-label {
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.vis-stack-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.5rem;
}

.vis-tech-pill {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.5rem 0.75rem;
  border-radius: 9px;
  background: var(--pill-color, var(--accent-glow));
  border: 1px solid rgba(255, 255, 255, 0.06);
  font-size: 0.78rem;
  font-weight: 500;
  color: var(--text-primary);
}

html.light .vis-tech-pill {
  border: 1px solid rgba(0, 0, 0, 0.06);
}

.vis-tech-pill .pi {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

/* Stats row */
.vis-stats-row {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 18px;
  padding: 1.1rem 1.5rem;
  display: flex;
  align-items: center;
  justify-content: space-around;
}

.vis-stat {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.2rem;
}

.vis-stat-num {
  font-size: 1.4rem;
  font-weight: 900;
  letter-spacing: -0.03em;
  background: var(--gradient-accent);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.vis-stat-label {
  font-size: 0.68rem;
  color: var(--text-muted);
  font-weight: 500;
}

.vis-stat-divider {
  width: 1px;
  height: 28px;
  background: var(--border);
}

/* ── Responsive ── */
@media (max-width: 1024px) {
  .hero-inner {
    grid-template-columns: 1fr 360px;
    gap: 3rem;
  }
}

@media (max-width: 820px) {
  .hero {
    padding: 6rem 0 3.5rem;
    align-items: flex-start;
  }

  .hero-inner {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .hero-visual {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 0.75rem;
  }

  .vis-stats-row {
    grid-column: 1 / -1;
  }
}

@media (max-width: 540px) {
  .hero-visual {
    grid-template-columns: 1fr;
  }

  .vis-stats-row {
    grid-column: auto;
  }

  .hero-title {
    margin-bottom: 1.25rem;
  }
}
</style>
