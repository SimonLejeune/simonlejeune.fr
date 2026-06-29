<template>
  <section id="experience">
    <div class="container">
      <div class="section-eyebrow">
        <span class="section-number">03</span>
        <span class="section-rule" />
        <span class="section-label">Parcours</span>
      </div>
      <h2 class="section-title">Expé<em>riences</em></h2>

      <div class="timeline">
        <div
          v-for="(exp, i) in experiences"
          :key="exp.company + exp.period"
          class="timeline-item fade-up"
          :style="{ transitionDelay: `${i * 100}ms` }"
        >
          <div class="timeline-aside">
            <div class="timeline-period">{{ exp.period }}</div>
            <span v-if="exp.current" class="badge-current">En poste</span>
          </div>

          <div class="timeline-body">
            <div class="exp-company-row">
              <span class="exp-company">{{ exp.company }}</span>
              <span class="exp-type-chip">{{ exp.type }}</span>
            </div>
            <h3 class="exp-role">{{ exp.role }}</h3>

            <p v-if="exp.description" class="exp-desc">{{ exp.description }}</p>

            <div v-if="exp.missions?.length" class="missions">
              <div
                v-for="mission in exp.missions"
                :key="mission.client"
                class="mission"
              >
                <div class="mission-client">
                  <i class="pi pi-chevron-right" />
                  {{ mission.client }}
                </div>
                <p class="mission-desc">{{ mission.desc }}</p>
              </div>
            </div>

            <div class="exp-tags">
              <span v-for="tag in exp.tags" :key="tag" class="tag">{{ tag }}</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Vie associative -->
      <div class="assoc-section fade-up">
        <div class="assoc-eyebrow">
          <span class="section-number" style="font-size: 0.65rem">Extra</span>
          <span class="section-rule" style="max-width: 40px" />
          <span class="section-label">Vie associative</span>
        </div>

        <div class="assoc-grid">
          <div
            v-for="item in associatif"
            :key="item.role"
            class="assoc-card"
          >
            <div class="assoc-top">
              <div class="assoc-icon">
                <i :class="item.icon" />
              </div>
              <span class="assoc-period">{{ item.period }}</span>
            </div>
            <h4 class="assoc-role">{{ item.role }}</h4>
            <p class="assoc-org">{{ item.org }}</p>
            <p v-if="item.desc" class="assoc-desc">{{ item.desc }}</p>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { onMounted } from 'vue'

const experiences = [
  {
    role: "Développeur d'applications mobiles",
    company: 'Niji',
    type: 'CDI',
    period: 'Sept. 2021 – aujourd\'hui',
    current: true,
    description:
      'ESN spécialisée en transformation digitale. Intervenant sur des missions clients variées en développement mobile (Flutter, Swift) et web.',
    missions: [
      {
        client: 'ADEO (Leroy Merlin, Bricoman…) — depuis févr. 2022',
        desc: 'Refonte complète de deux apps Flutter (demandes de stock et traitement), migration React → Vue.js pour la topologie des magasins, développement de routes BFF, participation au backend, contribution au Design System Flutter.',
      },
      {
        client: 'Coopérative U — application Courses U',
        desc: 'Maintenance et correction de bugs sur l\'application iOS Swift, refonte complète du parcours de paiement.',
      },
    ],
    highlights: [],
    tags: ['Flutter', 'Vue.js', 'Swift', 'iOS', 'BFF', 'Design System', 'Git', 'GitHub', 'JIRA', 'GitFlow'],
  },
  {
    role: "Développeur d'applications mobiles",
    company: 'Niji',
    type: 'Stage → CDI',
    period: 'Mars 2021 – aujourd\'hui',
    current: false,
    description:
      'Stage de fin d\'études chez Niji, converti en CDI à l\'issue. Mission sur l\'application Courses U de la Coopérative U en Swift iOS.',
    missions: [],
    highlights: [],
    tags: ['Swift', 'iOS', 'Git', 'GitLab', 'JIRA'],
  },
]

const associatif = [
  {
    icon: 'pi pi-users',
    role: 'Vice-président',
    org: 'Association E-mma · Epitech Lille',
    period: 'Avr. 2018 – Avr. 2019',
    desc: 'Association promouvant la mixité dans le numérique sur le campus Epitech Lille.',
  },
  {
    icon: 'pi pi-graduation-cap',
    role: 'Accompagnateur Développement',
    org: 'EPITECH Lille',
    period: 'Nov. 2018 – Mars 2019',
    desc: 'Animation d\'ateliers de code, développement d\'une plateforme e-learning, contact avec des lycées.',
  },
  {
    icon: 'pi pi-map',
    role: 'Participant',
    org: '4L Trophy',
    period: 'Févr. 2019',
    desc: 'Raid humanitaire étudiant à travers le Maroc au profit d\'enfants défavorisés.',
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
  document.querySelectorAll('#experience .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Timeline ── */
.timeline {
  display: flex;
  flex-direction: column;
  gap: 0;
  margin-bottom: 4rem;
  border-top: 1px solid var(--border-subtle);
}

.timeline-item {
  display: grid;
  grid-template-columns: 180px 1fr;
  gap: 2.5rem;
  padding: 2.5rem 0;
  border-bottom: 1px solid var(--border-subtle);
  position: relative;
}

.timeline-item::before {
  content: '';
  position: absolute;
  left: 180px;
  top: 0;
  bottom: 0;
  width: 1px;
  background: var(--border-subtle);
}

/* ── Aside ── */
.timeline-aside {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.5rem;
  padding-top: 0.2rem;
}

.timeline-period {
  font-size: 0.78rem;
  color: var(--text-muted);
  text-align: right;
  line-height: 1.5;
}

.badge-current {
  display: inline-flex;
  align-items: center;
  padding: 0.15rem 0.55rem;
  border-radius: 4px;
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  background: rgba(74, 222, 128, 0.1);
  color: #4ade80;
  border: 1px solid rgba(74, 222, 128, 0.2);
}

/* ── Body ── */
.timeline-body {
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  padding-left: 2rem;
}

.exp-company-row {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.exp-company {
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--accent-light);
}

.exp-type-chip {
  font-size: 0.65rem;
  font-weight: 600;
  letter-spacing: 0.08em;
  color: var(--text-muted);
  padding: 0.1rem 0.45rem;
  border-radius: 3px;
  border: 1px solid var(--border);
  text-transform: uppercase;
}

.exp-role {
  font-family: 'DM Serif Display', serif;
  font-size: 1.5rem;
  font-weight: 400;
  color: var(--text-primary);
  line-height: 1.2;
  letter-spacing: -0.02em;
}

.exp-desc {
  font-size: 0.875rem;
  color: var(--text-secondary);
  line-height: 1.7;
}

/* ── Missions ── */
.missions {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  padding: 0.85rem 1rem;
  background: var(--bg-secondary);
  border-radius: 6px;
  border-left: 2px solid var(--accent);
}

.mission-client {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.25rem;
}

.mission-client .pi {
  font-size: 0.6rem;
  color: var(--accent);
}

.mission-desc {
  font-size: 0.82rem;
  color: var(--text-secondary);
  line-height: 1.6;
  padding-left: 1rem;
}

.exp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  padding-top: 0.25rem;
}

/* ── Associatif ── */
.assoc-section {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.assoc-eyebrow {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.assoc-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0.75rem;
}

.assoc-card {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  padding: 1.25rem;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 8px;
  transition: border-color 0.2s ease, background 0.2s ease;
}

.assoc-card:hover {
  background: var(--bg-card-hover);
  border-color: var(--border);
}

.assoc-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.25rem;
}

.assoc-icon {
  width: 30px;
  height: 30px;
  border-radius: 6px;
  background: var(--accent-glow);
  border: 1px solid rgba(123, 108, 246, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 0.8rem;
}

.assoc-period {
  font-size: 0.7rem;
  color: var(--text-muted);
}

.assoc-role {
  font-size: 0.9rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.3;
}

.assoc-org {
  font-size: 0.78rem;
  color: var(--accent-light);
  font-weight: 500;
}

.assoc-desc {
  font-size: 0.78rem;
  color: var(--text-secondary);
  line-height: 1.55;
  margin-top: 0.2rem;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .timeline-item {
    grid-template-columns: 1fr;
    gap: 0.75rem;
    padding: 2rem 0;
  }

  .timeline-item::before {
    display: none;
  }

  .timeline-aside {
    flex-direction: row;
    align-items: center;
    gap: 0.75rem;
  }

  .timeline-period {
    text-align: left;
  }

  .timeline-body {
    padding-left: 0;
  }
}

@media (max-width: 768px) {
  .assoc-grid {
    grid-template-columns: 1fr 1fr;
    gap: 0.65rem;
  }

  .exp-role {
    font-size: 1.25rem;
  }
}

@media (max-width: 480px) {
  .assoc-grid {
    grid-template-columns: 1fr;
  }

  .timeline-item {
    padding: 1.5rem 0;
  }

  .missions {
    padding: 0.75rem;
  }
}
</style>
