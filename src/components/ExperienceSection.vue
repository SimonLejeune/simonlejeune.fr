<template>
  <section id="experience">
    <div class="container">
      <div class="section-eyebrow">Parcours</div>
      <h2 class="section-title">Expériences</h2>

      <div class="timeline">
        <div
          v-for="(exp, i) in experiences"
          :key="exp.company + exp.period"
          class="timeline-item fade-up"
          :style="{ transitionDelay: `${i * 100}ms` }"
        >
          <div class="tl-indicator">
            <div class="tl-dot" :class="{ current: exp.current }" />
            <div class="tl-line" />
          </div>

          <div class="tl-card">
            <div class="exp-header">
              <div class="exp-header-left">
                <div class="exp-company-row">
                  <span class="exp-company">{{ exp.company }}</span>
                  <span class="exp-type-chip">{{ exp.type }}</span>
                  <span v-if="exp.current" class="exp-current-badge">En poste</span>
                </div>
                <h3 class="exp-role">{{ exp.role }}</h3>
              </div>
              <div class="exp-period-wrap">
                <i class="pi pi-calendar" />
                {{ exp.period }}
              </div>
            </div>

            <p v-if="exp.description" class="exp-desc">{{ exp.description }}</p>

            <div v-if="exp.missions?.length" class="exp-missions">
              <div v-for="mission in exp.missions" :key="mission.client" class="mission-item">
                <div class="mission-marker" />
                <div>
                  <p class="mission-client">{{ mission.client }}</p>
                  <p class="mission-desc">{{ mission.desc }}</p>
                </div>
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
        <div class="assoc-eyebrow">Vie associative & extra</div>
        <div class="assoc-grid">
          <div
            v-for="(item, i) in associatif"
            :key="item.role"
            class="assoc-card fade-up"
            :style="{ transitionDelay: `${i * 80}ms` }"
          >
            <div class="assoc-icon-wrap">
              <i :class="item.icon" />
            </div>
            <div class="assoc-body">
              <p class="assoc-role">{{ item.role }}</p>
              <p class="assoc-org">{{ item.org }}</p>
              <p class="assoc-period">{{ item.period }}</p>
              <p v-if="item.desc" class="assoc-desc">{{ item.desc }}</p>
            </div>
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
    role: 'Développeur d\'applications mobiles',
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
    tags: ['Flutter', 'Vue.js', 'Swift', 'iOS', 'BFF', 'Design System', 'Git', 'GitHub', 'JIRA', 'GitFlow'],
  },
  {
    role: 'Développeur d\'applications mobiles',
    company: 'Niji',
    type: 'Stage → CDI',
    period: 'Mars 2021 – aujourd\'hui',
    current: false,
    description:
      'Stage de fin d\'études chez Niji, converti en CDI à l\'issue. Mission sur l\'application Courses U de la Coopérative U en Swift iOS.',
    missions: [],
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
  margin-bottom: 4rem;
}

.timeline-item {
  display: grid;
  grid-template-columns: 24px 1fr;
  gap: 1.75rem;
}

.tl-indicator {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding-top: 6px;
}

.tl-dot {
  width: 13px;
  height: 13px;
  border-radius: 50%;
  background: var(--accent);
  border: 2.5px solid var(--bg-primary);
  box-shadow: 0 0 0 3px rgba(124, 106, 247, 0.22);
  flex-shrink: 0;
  z-index: 1;
}

.tl-dot.current {
  background: var(--accent-green);
  box-shadow: 0 0 0 3px rgba(74, 222, 128, 0.2), 0 0 12px rgba(74, 222, 128, 0.4);
}

.tl-line {
  flex: 1;
  width: 1.5px;
  background: linear-gradient(to bottom, var(--border-bright) 0%, transparent 100%);
  margin-top: 6px;
  margin-bottom: -1rem;
}

.timeline-item:last-child .tl-line {
  display: none;
}

/* ── Timeline card ── */
.tl-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 18px;
  padding: 1.5rem 1.75rem;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
  margin-bottom: 1.25rem;
  transition: border-color 0.25s ease;
}

.tl-card:hover {
  border-color: var(--border-bright);
}

.exp-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

.exp-header-left {
  display: flex;
  flex-direction: column;
  gap: 0.3rem;
}

.exp-company-row {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.exp-company {
  font-size: 0.82rem;
  font-weight: 700;
  color: var(--text-secondary);
}

.exp-type-chip {
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--accent-light);
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.2);
  padding: 0.15rem 0.5rem;
  border-radius: 5px;
}

.exp-current-badge {
  font-size: 0.65rem;
  font-weight: 700;
  padding: 0.15rem 0.55rem;
  border-radius: 999px;
  background: rgba(74, 222, 128, 0.1);
  color: var(--accent-green);
  border: 1px solid rgba(74, 222, 128, 0.25);
}

.exp-role {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.015em;
  line-height: 1.25;
}

.exp-period-wrap {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  font-size: 0.75rem;
  color: var(--text-muted);
  white-space: nowrap;
  flex-shrink: 0;
}

.exp-period-wrap .pi {
  font-size: 0.7rem;
}

.exp-desc {
  font-size: 0.875rem;
  color: var(--text-secondary);
  line-height: 1.7;
}

/* Missions */
.exp-missions {
  display: flex;
  flex-direction: column;
  gap: 0.65rem;
  background: rgba(124, 106, 247, 0.04);
  border: 1px solid rgba(124, 106, 247, 0.1);
  border-radius: 12px;
  padding: 0.85rem 1rem;
}

.mission-item {
  display: flex;
  gap: 0.65rem;
  align-items: flex-start;
}

.mission-marker {
  width: 5px;
  height: 5px;
  border-radius: 50%;
  background: var(--accent);
  flex-shrink: 0;
  margin-top: 7px;
}

.mission-client {
  font-size: 0.8rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.15rem;
}

.mission-desc {
  font-size: 0.78rem;
  color: var(--text-secondary);
  line-height: 1.55;
}

.exp-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

/* ── Associatif ── */
.assoc-section {
  margin-top: 0;
}

.assoc-eyebrow {
  font-size: 0.68rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--text-muted);
  margin-bottom: 1.25rem;
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.assoc-eyebrow::before {
  content: '';
  display: block;
  width: 16px;
  height: 1px;
  background: var(--border-bright);
}

.assoc-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.assoc-card {
  display: flex;
  gap: 0.85rem;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 1.1rem;
  transition: border-color 0.2s ease, transform 0.2s ease;
}

.assoc-card:hover {
  border-color: var(--border-bright);
  transform: translateY(-2px);
}

.assoc-icon-wrap {
  width: 34px;
  height: 34px;
  border-radius: 9px;
  background: var(--accent-warm-glow);
  border: 1px solid rgba(251, 146, 60, 0.18);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-warm);
  font-size: 0.8rem;
  flex-shrink: 0;
}

.assoc-body {
  display: flex;
  flex-direction: column;
  gap: 0.15rem;
}

.assoc-role {
  font-size: 0.85rem;
  font-weight: 700;
  color: var(--text-primary);
}

.assoc-org {
  font-size: 0.75rem;
  color: var(--accent-light);
  font-weight: 500;
}

.assoc-period {
  font-size: 0.68rem;
  color: var(--text-muted);
  margin-bottom: 0.2rem;
}

.assoc-desc {
  font-size: 0.75rem;
  color: var(--text-secondary);
  line-height: 1.5;
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .timeline-item {
    grid-template-columns: 1fr;
  }

  .tl-indicator {
    display: none;
  }

  .tl-card {
    padding: 1.25rem;
    margin-bottom: 0.75rem;
  }

  .assoc-grid {
    grid-template-columns: 1fr;
  }

  .assoc-card:hover {
    transform: none;
  }
}

@media (max-width: 480px) {
  .exp-header {
    flex-direction: column;
    gap: 0.5rem;
  }
}
</style>
