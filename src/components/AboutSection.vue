<template>
  <section id="about" class="about-section">
    <div class="container">
      <div class="section-eyebrow">À propos</div>
      <h2 class="section-title">Qui suis-je ?</h2>

      <!-- Bento grid principale -->
      <div class="bento-grid">

        <!-- Bio — grande carte gauche -->
        <div class="bento-card bento-bio fade-up">
          <div class="bento-card-inner">
            <div class="bio-header">
              <div class="bio-avatar">SL</div>
              <div>
                <p class="bio-name">Simon Lejeune</p>
                <p class="bio-tagline">Dev mobile → frontend web</p>
              </div>
            </div>
            <div class="bio-text">
              <p>
                Mon parcours a démarré sur <strong>mobile</strong> —
                d'abord avec <strong>Swift</strong> sur iOS, puis
                <strong>Flutter</strong> pour le cross-platform. Avec le temps
                j'ai voulu élargir mon terrain de jeu et je me suis orienté vers le
                <strong>frontend web avec Vue.js</strong>, qui est aujourd'hui ma
                stack principale.
              </p>
              <p>
                En parallèle je m'intéresse au <strong>backend</strong>
                (Kotlin, Java, Spring Boot) et au <strong>DevOps</strong> — parce
                que comprendre ce qu'il y a derrière l'interface, ça change vraiment
                la façon de coder.
              </p>
              <p>
                En dehors du travail, j'aime bidouiller.
                <strong>Self-hosting</strong>, home lab, Raspberry Pi — si c'est
                traficable, je teste.
              </p>
            </div>
          </div>
        </div>

        <!-- Skills grid — droite -->
        <div class="bento-skills fade-up">
          <div
            v-for="category in skillCategories"
            :key="category.label"
            class="bento-card skill-card"
          >
            <div class="skill-card-header">
              <div class="skill-icon-wrap">
                <i :class="category.icon" />
              </div>
              <span class="skill-cat-name">{{ category.label }}</span>
            </div>
            <div class="skill-pills">
              <span
                v-for="skill in category.skills"
                :key="skill.name"
                class="skill-pill"
                :class="skill.level"
              >
                {{ skill.name }}
              </span>
            </div>
          </div>
        </div>

        <!-- Intérêts — ligne du bas -->
        <div
          v-for="(interest, i) in interests"
          :key="interest.label"
          class="bento-card bento-interest fade-up"
          :style="{ transitionDelay: `${i * 60}ms` }"
        >
          <div class="interest-icon-wrap">
            <i :class="interest.icon" />
          </div>
          <p class="interest-title">{{ interest.label }}</p>
          <p class="interest-desc">{{ interest.desc }}</p>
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
  {
    icon: 'pi pi-home',
    label: 'Self-hosting',
    desc: 'Héberger ses propres services, bidouiller son infra, garder le contrôle.',
  },
  {
    icon: 'pi pi-star',
    label: 'Side projects',
    desc: 'Des projets perso pour explorer de nouvelles technos, souvent à fond.',
  },
  {
    icon: 'pi pi-wrench',
    label: 'Bricolage tech',
    desc: 'Raspberry Pi, home lab, automatisation — si c\'est bidouillable, je teste.',
  },
  {
    icon: 'pi pi-search',
    label: 'Veille techno',
    desc: 'Toujours à l\'affût de nouvelles stacks, frameworks ou patterns.',
  },
]

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) entry.target.classList.add('visible')
      })
    },
    { threshold: 0.08 },
  )
  document.querySelectorAll('#about .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Bento grid ── */
.bento-grid {
  display: grid;
  grid-template-columns: 1fr 1fr 1fr 1fr;
  grid-template-rows: auto auto;
  gap: 1rem;
}

/* Bio card: 2 cols left, full height */
.bento-bio {
  grid-column: 1 / 3;
  grid-row: 1;
}

/* Skills: 2 cols right, 2x2 grid */
.bento-skills {
  grid-column: 3 / 5;
  grid-row: 1;
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.75rem;
}

/* Interests: full bottom row, 4 cols */
.bento-interest {
  grid-row: 2;
}

/* ── Base card ── */
.bento-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 18px;
  padding: 1.5rem;
  position: relative;
  overflow: hidden;
  transition: border-color 0.25s ease, transform 0.25s ease;
}

.bento-card:hover {
  border-color: var(--border-bright);
}

/* ── Bio card ── */
.bento-card-inner {
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  height: 100%;
}

.bio-header {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.bio-avatar {
  width: 44px;
  height: 44px;
  border-radius: 12px;
  background: var(--gradient-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8rem;
  font-weight: 800;
  color: #fff;
  flex-shrink: 0;
}

.bio-name {
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--text-primary);
}

.bio-tagline {
  font-size: 0.75rem;
  color: var(--accent-light);
  font-weight: 500;
  margin-top: 0.1rem;
}

.bio-text {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.bio-text p {
  font-size: 0.88rem;
  color: var(--text-secondary);
  line-height: 1.75;
}

.bio-text strong {
  color: var(--text-primary);
  font-weight: 600;
}

/* ── Skill card ── */
.skill-card {
  padding: 1.1rem;
}

.skill-card-header {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  margin-bottom: 0.75rem;
}

.skill-icon-wrap {
  width: 26px;
  height: 26px;
  border-radius: 7px;
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 0.7rem;
  flex-shrink: 0;
}

.skill-cat-name {
  font-size: 0.72rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text-secondary);
}

.skill-pills {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
}

.skill-pill {
  display: inline-flex;
  align-items: center;
  padding: 0.18rem 0.6rem;
  border-radius: 6px;
  font-size: 0.7rem;
  font-weight: 600;
  letter-spacing: 0.02em;
}

.skill-pill.strong {
  background: rgba(124, 106, 247, 0.12);
  color: var(--accent-light);
  border: 1px solid rgba(124, 106, 247, 0.22);
}

.skill-pill.medium {
  background: rgba(99, 179, 237, 0.1);
  color: #90cdf4;
  border: 1px solid rgba(99, 179, 237, 0.18);
}

.skill-pill.learning {
  background: rgba(251, 146, 60, 0.1);
  color: var(--accent-warm);
  border: 1px solid rgba(251, 146, 60, 0.18);
}

/* ── Interest cards ── */
.bento-interest {
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
}

.bento-interest:hover {
  transform: translateY(-3px);
}

.interest-icon-wrap {
  width: 36px;
  height: 36px;
  border-radius: 9px;
  background: var(--accent-warm-glow);
  border: 1px solid rgba(251, 146, 60, 0.18);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-warm);
  font-size: 0.85rem;
}

.interest-title {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--text-primary);
}

.interest-desc {
  font-size: 0.75rem;
  color: var(--text-muted);
  line-height: 1.55;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .bento-grid {
    grid-template-columns: 1fr 1fr;
  }

  .bento-bio {
    grid-column: 1 / -1;
  }

  .bento-skills {
    grid-column: 1 / -1;
    grid-row: 2;
  }

  .bento-interest {
    grid-row: 3;
  }
}

@media (max-width: 600px) {
  .bento-grid {
    grid-template-columns: 1fr 1fr;
    gap: 0.75rem;
  }

  .bento-skills {
    grid-template-columns: 1fr 1fr;
  }

  .bento-interest {
    grid-row: auto;
  }
}

@media (max-width: 420px) {
  .bento-grid {
    grid-template-columns: 1fr;
  }

  .bento-skills {
    grid-template-columns: 1fr;
  }
}
</style>
