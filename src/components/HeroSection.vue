<template>
  <section id="hero" class="hero">
    <div class="hero-bg-grid" aria-hidden="true" />

    <div class="container hero-inner">
      <div class="hero-top fade-up">
        <span class="hero-eyebrow">
          <span class="eyebrow-dot" />
          Développeur Mobile & Web · Disponible
        </span>
        <div class="hero-social">
          <a
            v-for="link in links"
            :key="link.label"
            :href="link.url"
            target="_blank"
            rel="noopener"
            class="hero-social-link"
            :aria-label="link.label"
          >
            <i :class="link.icon" />
          </a>
        </div>
      </div>

      <div class="hero-name-wrap">
        <h1 class="hero-name">
          <span class="name-first fade-up">Simon</span>
          <span class="name-last fade-up"><em>Lejeune</em></span>
        </h1>
      </div>

      <div class="hero-bottom fade-up">
        <p class="hero-subtitle">
          Parti du mobile — Swift, Flutter — je me suis tourné vers le frontend web
          avec Vue.js. Curieux, bricoleur, toujours partant pour explorer une nouvelle techno.
        </p>

        <div class="hero-cta">
          <a
            href="#projects"
            class="cta-primary"
            @click.prevent="scrollTo('projects')"
          >
            Voir mes projets
            <i class="pi pi-arrow-right" />
          </a>
          <a
            href="#about"
            class="cta-ghost"
            @click.prevent="scrollTo('about')"
          >
            En savoir plus
          </a>
        </div>
      </div>

      <div class="hero-stack fade-up" aria-label="Technologies">
        <span class="stack-label">Stack</span>
        <div class="stack-items">
          <span v-for="tech in stack" :key="tech" class="stack-item">{{ tech }}</span>
        </div>
      </div>
    </div>

    <div class="hero-scroll-hint fade-up" aria-hidden="true">
      <span class="scroll-line" />
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const stack = ['Vue.js', 'Flutter', 'TypeScript', 'Swift', 'Kotlin', 'Git']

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
    setTimeout(() => el.classList.add('visible'), 80 + i * 100)
  })
})
</script>

<style scoped>
/* ── Hero shell ── */
.hero {
  min-height: 100svh;
  display: flex;
  flex-direction: column;
  justify-content: center;
  position: relative;
  /* pas d'overflow:hidden — la grille est bornée par inset:0 + mask-image,
     inutile de clipper la section entière et ça rogne les descenders serif */
  padding: 9rem 0 5rem;
}

.hero-bg-grid {
  position: absolute;
  inset: 0;
  background-image:
    linear-gradient(var(--rule-color) 1px, transparent 1px),
    linear-gradient(90deg, var(--rule-color) 1px, transparent 1px);
  background-size: 60px 60px;
  mask-image: radial-gradient(ellipse 80% 70% at 50% 0%, black 20%, transparent 100%);
  pointer-events: none;
}

/* ── Inner layout ── */
.hero-inner {
  position: relative;
  z-index: 1;
  display: flex;
  flex-direction: column;
  gap: 3rem;
}

/* ── Top row ── */
.hero-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.hero-eyebrow {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  font-size: 0.75rem;
  font-weight: 500;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  text-transform: uppercase;
}

.eyebrow-dot {
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: #4ade80;
  box-shadow: 0 0 8px rgba(74, 222, 128, 0.6);
  animation: pulse 2s ease infinite;
  flex-shrink: 0;
}

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.4; }
}

.hero-social {
  display: flex;
  gap: 0.5rem;
}

.hero-social-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 6px;
  border: 1px solid var(--border);
  color: var(--text-muted);
  font-size: 0.9rem;
  transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.hero-social-link:hover {
  color: var(--text-primary);
  border-color: var(--border);
  background: var(--bg-secondary);
}

/* ── Name block ── */
.hero-name-wrap {
  /* marge négative pour rapprocher les deux lignes visuellement */
  margin-bottom: 0.5rem;
}

.hero-name {
  /* display: block — pas de flex pour ne pas contraindre les descenders */
  display: block;
  letter-spacing: -0.04em;
  /* line-height généreux pour que les descenders ne chevauchent pas la ligne suivante */
  line-height: 0.92;
}

.name-first,
.name-last {
  display: block;
  font-family: 'DM Serif Display', serif;
  font-size: clamp(4rem, 12vw, 10rem);
  font-weight: 400;
}

.name-first {
  color: var(--text-secondary);
}

.name-last {
  /* padding-bottom généreux pour les descenders du serif italic */
  padding-bottom: 0.25em;
}

.name-last em {
  font-style: italic;
  color: var(--text-primary);
}

/* ── Bottom row ── */
.hero-bottom {
  display: flex;
  align-items: flex-start;
  gap: 3rem;
  flex-wrap: wrap;
}

.hero-subtitle {
  flex: 1;
  min-width: 260px;
  font-size: clamp(0.95rem, 1.5vw, 1.05rem);
  color: var(--text-secondary);
  line-height: 1.75;
  max-width: 460px;
}

.hero-cta {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  flex-shrink: 0;
  flex-wrap: wrap;
  padding-top: 0.25rem;
}

.cta-primary {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.7rem 1.4rem;
  border-radius: 6px;
  background: var(--accent);
  color: #fff;
  font-size: 0.85rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  text-decoration: none;
  transition: background 0.2s ease, transform 0.15s ease;
}

.cta-primary:hover {
  background: var(--accent-light);
  transform: translateY(-2px);
}

.cta-primary .pi {
  font-size: 0.75rem;
  transition: transform 0.2s ease;
}

.cta-primary:hover .pi {
  transform: translateX(3px);
}

.cta-ghost {
  display: inline-flex;
  align-items: center;
  padding: 0.7rem 1.2rem;
  border-radius: 6px;
  border: 1px solid var(--border);
  color: var(--text-secondary);
  font-size: 0.85rem;
  font-weight: 500;
  text-decoration: none;
  transition: border-color 0.2s ease, color 0.2s ease, transform 0.15s ease;
}

.cta-ghost:hover {
  border-color: var(--text-muted);
  color: var(--text-primary);
  transform: translateY(-2px);
}

/* ── Stack ── */
.hero-stack {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding-top: 0.5rem;
  border-top: 1px solid var(--border-subtle);
}

.stack-label {
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--text-muted);
  flex-shrink: 0;
}

.stack-items {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.stack-item {
  font-size: 0.75rem;
  font-weight: 500;
  color: var(--text-muted);
  padding: 0.15rem 0.55rem;
  border-radius: 4px;
  border: 1px solid var(--border-subtle);
  transition: color 0.2s ease, border-color 0.2s ease;
}

.stack-item:hover {
  color: var(--text-secondary);
  border-color: var(--border);
}

/* ── Scroll hint ── */
.hero-scroll-hint {
  position: absolute;
  bottom: 2.5rem;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  flex-direction: column;
  align-items: center;
}

.scroll-line {
  display: block;
  width: 1px;
  height: 50px;
  background: linear-gradient(to bottom, var(--border), transparent);
  animation: scrollDown 1.8s ease infinite;
}

@keyframes scrollDown {
  0% { transform: scaleY(0); transform-origin: top; opacity: 0; }
  40% { transform: scaleY(1); transform-origin: top; opacity: 1; }
  100% { transform: scaleY(1); transform-origin: bottom; opacity: 0; }
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .hero {
    padding: 7rem 0 4rem;
    justify-content: flex-start;
  }

  .hero-inner {
    gap: 1.75rem;
  }

  .hero-top {
    flex-wrap: wrap;
    gap: 0.75rem;
  }

  .hero-bottom {
    flex-direction: column;
    gap: 1.5rem;
  }

  .hero-subtitle {
    max-width: 100%;
    min-width: 0;
  }

  .hero-stack {
    flex-wrap: wrap;
    gap: 0.6rem;
  }
}

@media (max-width: 480px) {
  .hero {
    padding: 5.5rem 0 3rem;
  }

  .hero-inner {
    gap: 1.5rem;
  }

  .hero-cta {
    flex-direction: column;
    align-items: stretch;
    width: 100%;
  }

  .cta-primary,
  .cta-ghost {
    justify-content: center;
    text-align: center;
    width: 100%;
  }

  .hero-scroll-hint {
    display: none;
  }

  .hero-eyebrow {
    font-size: 0.68rem;
  }

  .hero-stack {
    gap: 0.5rem;
  }
}
</style>
