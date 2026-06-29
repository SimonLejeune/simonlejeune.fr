<template>
  <section id="about">
    <div class="container">
      <div class="section-eyebrow">
        <span class="section-number">01</span>
        <span class="section-rule" />
        <span class="section-label">À propos</span>
      </div>
      <h2 class="section-title">Qui <em>suis-je ?</em></h2>

      <div class="about-layout">
        <div class="about-intro fade-up">
          <p>
            Mon parcours dev a démarré sur <strong>mobile</strong> — d'abord
            avec <strong>Swift</strong> sur iOS, puis <strong>Flutter</strong>
            pour le cross-platform. Avec le temps j'ai voulu élargir mon terrain
            de jeu et je me suis orienté vers le
            <strong>frontend web avec Vue.js</strong>, qui est aujourd'hui ma
            stack principale.
          </p>
          <p>
            En parallèle je m'intéresse de plus en plus au
            <strong>backend</strong> (Kotlin, Java, Spring Boot) et au
            <strong>DevOps</strong> — parce que comprendre ce qu'il y a derrière
            l'interface, ça change vraiment la façon de coder.
          </p>
          <p>
            En dehors du travail, j'aime bidouiller. Dernièrement je me suis
            lancé dans le <strong>self-hosting</strong> — héberger ses propres
            services, comprendre l'infra, garder le contrôle. Quand quelque
            chose m'accroche, je suis dedans à fond jusqu'à en maîtriser les
            rouages.
          </p>

          <div class="interests-row">
            <div
              v-for="interest in interests"
              :key="interest.label"
              class="interest-chip"
            >
              <i :class="interest.icon" />
              <span>{{ interest.label }}</span>
            </div>
          </div>
        </div>

        <div class="skills-panel fade-up">
          <div class="skills-legend">
            <span class="legend-item"><span class="ld strong" />Maîtrisé</span>
            <span class="legend-item"><span class="ld medium" />Solide</span>
            <span class="legend-item"><span class="ld learning" />En cours</span>
          </div>

          <div
            v-for="category in skillCategories"
            :key="category.label"
            class="skill-block"
          >
            <div class="skill-block-header">
              <i :class="category.icon" />
              <span>{{ category.label }}</span>
            </div>
            <div class="skill-list">
              <div
                v-for="skill in category.skills"
                :key="skill.name"
                class="skill-row"
              >
                <span class="skill-name">{{ skill.name }}</span>
                <span :class="['skill-level', skill.level]" />
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const skillCategories = [
  {
    label: 'Mobile',
    icon: 'pi pi-mobile',
    skills: [
      { name: 'Flutter', level: 'strong' },
      { name: 'Dart', level: 'strong' },
      { name: 'Swift', level: 'medium' },
      { name: 'iOS', level: 'medium' },
    ],
  },
  {
    label: 'Frontend',
    icon: 'pi pi-desktop',
    skills: [
      { name: 'Vue.js', level: 'strong' },
      { name: 'TypeScript', level: 'strong' },
      { name: 'HTML / CSS', level: 'strong' },
      { name: 'Vite', level: 'medium' },
    ],
  },
  {
    label: 'Backend & Intérêts',
    icon: 'pi pi-server',
    skills: [
      { name: 'Kotlin', level: 'learning' },
      { name: 'Java', level: 'learning' },
      { name: 'Spring Boot', level: 'learning' },
      { name: 'Node.js', level: 'medium' },
    ],
  },
  {
    label: 'Outils & DevOps',
    icon: 'pi pi-wrench',
    skills: [
      { name: 'Git / GitHub', level: 'strong' },
      { name: 'Docker', level: 'medium' },
      { name: 'Self-hosting', level: 'medium' },
      { name: 'CI/CD', level: 'learning' },
    ],
  },
]

const interests = [
  { icon: 'pi pi-home', label: 'Self-hosting' },
  { icon: 'pi pi-star', label: 'Side projects' },
  { icon: 'pi pi-wrench', label: 'Bricolage tech' },
  { icon: 'pi pi-search', label: 'Veille techno' },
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
  document.querySelectorAll('#about .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Layout ── */
.about-layout {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 5rem;
  align-items: start;
}

/* ── Intro ── */
.about-intro {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.about-intro p {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.85;
}

.about-intro strong {
  color: var(--text-primary);
  font-weight: 600;
}

/* ── Interests ── */
.interests-row {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
  padding-top: 0.5rem;
  border-top: 1px solid var(--border-subtle);
  margin-top: 0.25rem;
}

.interest-chip {
  display: inline-flex;
  align-items: center;
  gap: 0.45rem;
  padding: 0.3rem 0.75rem;
  border-radius: 4px;
  border: 1px solid var(--border);
  font-size: 0.78rem;
  color: var(--text-secondary);
  background: var(--bg-card);
  transition: color 0.2s ease, border-color 0.2s ease;
}

.interest-chip:hover {
  color: var(--text-primary);
  border-color: var(--border);
}

.interest-chip .pi {
  font-size: 0.75rem;
  color: var(--accent);
}

/* ── Skills panel ── */
.skills-panel {
  display: flex;
  flex-direction: column;
  gap: 0;
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  /* pas d'overflow:hidden — peut rogner du texte sur mobile */
}

.skills-legend {
  display: flex;
  align-items: center;
  gap: 1.25rem;
  padding: 0.85rem 1.25rem;
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-subtle);
}

.legend-item {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  font-size: 0.7rem;
  color: var(--text-muted);
}

.ld {
  display: block;
  width: 6px;
  height: 6px;
  border-radius: 50%;
}

.ld.strong { background: var(--accent-light); }
.ld.medium { background: #63b3ed; }
.ld.learning { background: #f6ad55; }

/* ── Skill blocks ── */
.skill-block {
  border-bottom: 1px solid var(--border-subtle);
}

.skill-block:last-child {
  border-bottom: none;
}

.skill-block-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1.25rem 0.5rem;
  font-size: 0.72rem;
  font-weight: 600;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.skill-block-header .pi {
  font-size: 0.75rem;
}

.skill-list {
  display: flex;
  flex-direction: column;
  padding: 0 1.25rem 0.85rem;
  gap: 0;
}

.skill-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.35rem 0;
  border-bottom: 1px solid var(--border-subtle);
}

.skill-row:last-child {
  border-bottom: none;
}

.skill-name {
  font-size: 0.85rem;
  color: var(--text-secondary);
}

.skill-level {
  display: block;
  width: 8px;
  height: 8px;
  border-radius: 50%;
}

.skill-level.strong {
  background: var(--accent-light);
  box-shadow: 0 0 6px rgba(157, 143, 255, 0.5);
}

.skill-level.medium {
  background: #63b3ed;
  box-shadow: 0 0 6px rgba(99, 179, 237, 0.4);
}

.skill-level.learning {
  background: #f6ad55;
  box-shadow: 0 0 6px rgba(246, 173, 85, 0.4);
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .about-layout {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }
}

@media (max-width: 480px) {
  .about-intro p {
    font-size: 0.95rem;
  }

  .interests-row {
    gap: 0.5rem;
  }

  .skill-row {
    padding: 0.4rem 0;
  }
}
</style>
