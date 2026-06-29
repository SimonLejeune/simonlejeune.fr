<template>
  <section id="projects">
    <div class="container">
      <div class="section-eyebrow">Réalisations</div>
      <h2 class="section-title">Mes projets</h2>

      <!-- Featured project -->
      <article class="featured-card fade-up">
        <div class="featured-content">
          <div class="featured-meta">
            <span class="project-type-badge">{{ featured.type }}</span>
            <div class="featured-links">
              <a
                v-if="featured.github"
                :href="featured.github"
                target="_blank"
                rel="noopener"
                class="card-link"
                title="Code source"
              >
                <i class="pi pi-github" />
              </a>
              <a
                v-if="featured.url"
                :href="featured.url"
                target="_blank"
                rel="noopener"
                class="card-link"
                title="Voir le site"
              >
                <i class="pi pi-external-link" />
              </a>
            </div>
          </div>
          <h3 class="featured-title">{{ featured.title }}</h3>
          <p class="featured-desc">{{ featured.description }}</p>
          <div class="featured-tags">
            <span v-for="tag in featured.tags" :key="tag" class="tag">{{ tag }}</span>
          </div>
        </div>
        <div class="featured-visual">
          <div class="featured-icon-wrap">
            <i :class="featured.icon" />
          </div>
          <div class="featured-deco-lines">
            <span v-for="n in 5" :key="n" class="deco-line" :style="{ width: `${30 + n * 12}%`, animationDelay: `${n * 0.4}s` }" />
          </div>
        </div>
      </article>

      <!-- Grid of remaining projects -->
      <div class="projects-grid">
        <article
          v-for="(project, i) in secondaryProjects"
          :key="project.title"
          class="project-card fade-up"
          :style="{ transitionDelay: `${i * 90}ms` }"
        >
          <div class="card-top">
            <div class="card-icon">
              <i :class="project.icon" />
            </div>
            <div class="card-top-right">
              <span v-if="project.type" class="project-type-badge small">{{ project.type }}</span>
              <div class="card-links">
                <a
                  v-if="project.github"
                  :href="project.github"
                  target="_blank"
                  rel="noopener"
                  class="card-link"
                  title="Code source"
                >
                  <i class="pi pi-github" />
                </a>
                <a
                  v-if="project.url"
                  :href="project.url"
                  target="_blank"
                  rel="noopener"
                  class="card-link"
                  title="Voir le site"
                >
                  <i class="pi pi-external-link" />
                </a>
              </div>
            </div>
          </div>

          <h3 class="card-title">{{ project.title }}</h3>
          <p class="card-desc">{{ project.description }}</p>

          <div class="card-tags">
            <span v-for="tag in project.tags" :key="tag" class="tag">{{ tag }}</span>
          </div>
        </article>
      </div>

      <!-- Footer CTA -->
      <div class="projects-cta fade-up">
        <a href="https://github.com/simonlejeune" target="_blank" rel="noopener" class="cta-github">
          <i class="pi pi-github" />
          Voir plus sur GitHub
          <i class="pi pi-arrow-up-right cta-arrow" />
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const allProjects = [
  {
    title: 'De gauche ou de droite',
    description:
      'Application web pour débattre et voter si un sujet est plutôt de gauche ou de droite.',
    icon: 'pi pi-envelope',
    type: 'Projet perso',
    tags: ['Vue.js', 'Node.js', 'TypeScript', 'Vite'],
    url: 'https://degaucheoudedroite.simonlejeune.fr/',
  },
  {
    title: 'Pokédex',
    description:
      'Application web de Pokédex permettant de consulter tous les Pokémon, leurs stats, types et évolutions. Données récupérées depuis la PokéAPI, interface fluide et réactive construite avec Vue.js.',
    icon: 'pi pi-star',
    type: 'Projet perso',
    tags: ['Vue.js', 'PokéAPI', 'TypeScript', 'Vite'],
    github: 'https://github.com/SimonLejeune',
    url: 'https://pokepedia.simonlejeune.fr',
  },
  {
    title: 'simonlejeune.fr',
    description:
      'Mon portfolio personnel — le site que vous consultez en ce moment. Single page app construite avec Vue 3, TypeScript et PrimeVue (thème Aura), déployée sur simonlejeune.fr.',
    icon: 'pi pi-user',
    type: 'Portfolio',
    tags: ['Vue.js', 'TypeScript', 'PrimeVue', 'Vite'],
    github: 'https://github.com/SimonLejeune',
    url: 'https://simonlejeune.fr',
  },
]

const featured = allProjects[0]!
const secondaryProjects = allProjects.slice(1)

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) entry.target.classList.add('visible')
      })
    },
    { threshold: 0.08 },
  )
  document.querySelectorAll('#projects .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Featured card ── */
.featured-card {
  display: grid;
  grid-template-columns: 1fr 280px;
  gap: 0;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 20px;
  overflow: hidden;
  margin-bottom: 1.25rem;
  transition: border-color 0.3s ease;
  position: relative;
}

.featured-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--gradient-accent);
  border-radius: 20px 20px 0 0;
}

.featured-card:hover {
  border-color: var(--border-bright);
}

.featured-content {
  padding: 2rem 2.25rem;
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.featured-meta {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.project-type-badge {
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--accent-light);
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.2);
  padding: 0.2rem 0.65rem;
  border-radius: 6px;
}

.project-type-badge.small {
  font-size: 0.6rem;
}

.featured-links,
.card-links {
  display: flex;
  gap: 0.4rem;
}

.card-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: 8px;
  border: 1px solid var(--border);
  color: var(--text-muted);
  font-size: 0.8rem;
  transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.card-link:hover {
  color: var(--text-primary);
  border-color: var(--accent);
  background: var(--accent-glow);
}

.featured-title {
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--text-primary);
  letter-spacing: -0.025em;
  line-height: 1.25;
}

.featured-desc {
  font-size: 0.9rem;
  color: var(--text-secondary);
  line-height: 1.7;
  flex: 1;
}

.featured-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

/* Featured visual panel */
.featured-visual {
  background: linear-gradient(
    160deg,
    rgba(124, 106, 247, 0.08) 0%,
    rgba(124, 106, 247, 0.03) 100%
  );
  border-left: 1px solid var(--border-subtle);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: 2rem;
  padding: 2rem;
  position: relative;
  overflow: hidden;
}

.featured-icon-wrap {
  width: 72px;
  height: 72px;
  border-radius: 20px;
  background: var(--gradient-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-size: 1.75rem;
  box-shadow: 0 8px 32px rgba(124, 106, 247, 0.35);
  position: relative;
  z-index: 1;
}

.featured-deco-lines {
  display: flex;
  flex-direction: column;
  gap: 6px;
  width: 100%;
  position: relative;
  z-index: 1;
}

.deco-line {
  display: block;
  height: 3px;
  border-radius: 999px;
  background: linear-gradient(90deg, var(--accent) 0%, transparent 100%);
  opacity: 0.25;
  animation: shimmer 3s ease-in-out infinite;
}

@keyframes shimmer {
  0%, 100% { opacity: 0.15; }
  50% { opacity: 0.35; }
}

/* ── Secondary grid ── */
.projects-grid {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: 1rem;
  margin-bottom: 3rem;
}

.project-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 18px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: border-color 0.25s ease, transform 0.25s ease, background 0.25s ease;
}

.project-card:hover {
  border-color: var(--border-bright);
  background: var(--bg-card-hover);
  transform: translateY(-3px);
}

.card-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
}

.card-top-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.4rem;
}

.card-icon {
  width: 42px;
  height: 42px;
  border-radius: 11px;
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.18);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 1rem;
}

.card-title {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.015em;
  line-height: 1.3;
}

.card-desc {
  font-size: 0.86rem;
  color: var(--text-secondary);
  line-height: 1.65;
  flex: 1;
}

.card-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  margin-top: 0.2rem;
}

/* ── Footer CTA ── */
.projects-cta {
  text-align: center;
}

.cta-github {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.5rem;
  border-radius: 12px;
  border: 1px solid var(--border-bright);
  color: var(--text-secondary);
  font-size: 0.875rem;
  font-weight: 500;
  text-decoration: none;
  transition: border-color 0.2s ease, color 0.2s ease, background 0.2s ease, transform 0.15s ease;
}

.cta-github:hover {
  border-color: var(--accent);
  color: var(--text-primary);
  background: var(--accent-glow);
  transform: translateY(-2px);
}

.cta-arrow {
  font-size: 0.7rem;
  transition: transform 0.2s ease;
}

.cta-github:hover .cta-arrow {
  transform: translate(2px, -2px);
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .featured-card {
    grid-template-columns: 1fr;
  }

  .featured-visual {
    border-left: none;
    border-top: 1px solid var(--border-subtle);
    padding: 1.5rem;
    flex-direction: row;
    gap: 1.25rem;
    height: 100px;
  }

  .featured-deco-lines {
    width: auto;
    flex: 1;
  }

  .featured-content {
    padding: 1.5rem;
  }
}

@media (max-width: 600px) {
  .projects-grid {
    grid-template-columns: 1fr;
  }
}
</style>
