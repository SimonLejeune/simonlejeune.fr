<template>
  <section id="projects">
    <div class="container">
      <div class="section-eyebrow">
        <span class="section-number">02</span>
        <span class="section-rule" />
        <span class="section-label">Réalisations</span>
      </div>
      <h2 class="section-title">Mes <em>projets</em></h2>

      <div class="projects-list">
        <a
          v-for="(project, i) in projects"
          :key="project.title"
          :href="project.url ?? project.github ?? '#'"
          :target="project.url || project.github ? '_blank' : undefined"
          rel="noopener"
          class="project-item fade-up"
          :style="{ transitionDelay: `${i * 80}ms` }"
          :aria-label="`${project.title} — ${project.type}`"
        >
          <div class="project-num">{{ String(i + 1).padStart(2, '0') }}</div>

          <div class="project-main">
            <div class="project-head">
              <span class="project-type">{{ project.type }}</span>
              <h3 class="project-title">{{ project.title }}</h3>
              <p class="project-desc">{{ project.description }}</p>
            </div>
            <div class="project-tags">
              <span v-for="tag in project.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>

          <div class="project-links">
            <span v-if="project.github" class="project-link-icon" title="Code source">
              <i class="pi pi-github" />
            </span>
            <span v-if="project.url" class="project-link-icon" title="Voir le site">
              <i class="pi pi-arrow-up-right" />
            </span>
          </div>
        </a>
      </div>

      <div class="projects-footer fade-up">
        <a
          href="https://github.com/simonlejeune"
          target="_blank"
          rel="noopener"
          class="github-link"
        >
          <i class="pi pi-github" />
          <span>Voir plus sur GitHub</span>
          <i class="pi pi-arrow-up-right" />
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const projects = [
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
      'Application web de Pokédex permettant de consulter tous les Pokémon, leurs stats, types et évolutions. Données récupérées depuis la PokéAPI.',
    icon: 'pi pi-star',
    type: 'Projet perso',
    tags: ['Vue.js', 'PokéAPI', 'TypeScript', 'Vite'],
    github: 'https://github.com/SimonLejeune',
    url: 'https://pokepedia.simonlejeune.fr',
  },
  {
    title: 'simonlejeune.fr',
    description:
      'Mon portfolio personnel — le site que vous consultez en ce moment. Single page app construite avec Vue 3, TypeScript et PrimeVue.',
    icon: 'pi pi-user',
    type: 'Portfolio',
    tags: ['Vue.js', 'TypeScript', 'PrimeVue', 'Vite'],
    github: 'https://github.com/SimonLejeune',
    url: 'https://simonlejeune.fr',
  },
]

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) entry.target.classList.add('visible')
      })
    },
    { threshold: 0.1 },
  )
  document.querySelectorAll('#projects .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Projects list ── */
.projects-list {
  display: flex;
  flex-direction: column;
  margin-bottom: 3rem;
  border-top: 1px solid var(--border-subtle);
}

.project-item {
  display: grid;
  grid-template-columns: 56px 1fr auto;
  gap: 2rem;
  align-items: start;
  padding: 2rem 0.75rem;
  border-bottom: 1px solid var(--border-subtle);
  text-decoration: none;
  cursor: pointer;
  border-radius: 6px;
  transition: background 0.2s ease;
}

.project-item:hover {
  background: var(--bg-secondary);
}

.project-item:hover .project-title {
  color: var(--accent-light);
}

.project-item:hover .project-link-icon {
  color: var(--text-primary);
  border-color: var(--border);
}

/* ── Number ── */
.project-num {
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  color: var(--text-muted);
  padding-top: 0.3rem;
  font-family: 'Inter', monospace;
}

/* ── Main content ── */
.project-main {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.project-head {
  display: flex;
  flex-direction: column;
  gap: 0.25rem;
}

.project-type {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--accent);
}

.project-title {
  font-family: 'DM Serif Display', serif;
  font-size: 1.6rem;
  font-weight: 400;
  color: var(--text-primary);
  line-height: 1.2;
  letter-spacing: -0.02em;
  transition: color 0.2s ease;
}

.project-desc {
  font-size: 0.9rem;
  color: var(--text-secondary);
  line-height: 1.65;
  max-width: 600px;
  margin-top: 0.15rem;
}

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

/* ── Links column ── */
.project-links {
  display: flex;
  gap: 0.4rem;
  padding-top: 0.25rem;
}

.project-link-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 6px;
  border: 1px solid var(--border-subtle);
  color: var(--text-muted);
  font-size: 0.85rem;
  transition: color 0.2s ease, border-color 0.2s ease;
}

/* ── Footer ── */
.projects-footer {
  display: flex;
  justify-content: center;
}

.github-link {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.7rem 1.4rem;
  border-radius: 6px;
  border: 1px solid var(--border);
  color: var(--text-secondary);
  font-size: 0.85rem;
  font-weight: 500;
  text-decoration: none;
  transition: color 0.2s ease, border-color 0.2s ease, transform 0.15s ease;
}

.github-link:hover {
  color: var(--text-primary);
  border-color: var(--text-muted);
  transform: translateY(-2px);
}

.github-link .pi:last-child {
  font-size: 0.75rem;
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .project-item {
    grid-template-columns: 36px 1fr;
    gap: 1rem;
    padding: 1.5rem 0.5rem;
  }

  .project-links {
    display: none;
  }

  .project-title {
    font-size: 1.3rem;
  }
}

@media (max-width: 480px) {
  .project-num {
    display: none;
  }

  .project-item {
    grid-template-columns: 1fr;
    gap: 0.75rem;
    padding: 1.25rem 0;
  }

  .project-desc {
    font-size: 0.85rem;
  }
}
</style>
