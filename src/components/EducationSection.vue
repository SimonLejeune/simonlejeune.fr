<template>
  <section id="education">
    <div class="container">
      <div class="section-eyebrow">
        <span class="section-number">04</span>
        <span class="section-rule" />
        <span class="section-label">Formations</span>
      </div>
      <h2 class="section-title">Parcours <em>académique</em></h2>

      <!-- Diplôme principal -->
      <div class="diploma-card fade-up">
        <div class="diploma-left">
          <div class="diploma-icon">
            <i class="pi pi-graduation-cap" />
          </div>
          <div class="diploma-info">
            <div class="diploma-badge">Bac+5</div>
            <h3 class="diploma-title">Expert en Technologies de l'Information</h3>
            <p class="diploma-school">Epitech — European Institute of Technology · Lille</p>
          </div>
        </div>
        <div class="diploma-right">
          <span class="diploma-years">2016 – 2021</span>
          <span class="diploma-duration">5 ans</span>
        </div>
        <p class="diploma-desc">
          À travers des projets concrets et une pédagogie par la pratique, Epitech m'a permis
          d'acquérir une solide maîtrise du développement logiciel. Autonomie, résolution de
          problèmes complexes, travail en équipe et innovation technique sont au cœur de cette
          formation d'excellence.
        </p>
      </div>

      <!-- Échange + stages layout -->
      <div class="secondary-grid">
        <!-- Année à l'étranger -->
        <div class="exchange-card fade-up">
          <div class="exchange-header">
            <div class="exchange-badge">Échange universitaire</div>
            <span class="exchange-year">2019 — 1 an</span>
          </div>
          <h3 class="exchange-title">Année académique à l'étranger</h3>
          <p class="exchange-school">UQAR — Université du Québec à Rimouski · Lévis, Canada</p>
          <p class="exchange-desc">
            Année académique passée au Québec dans le cadre du programme d'échange Epitech.
            Immersion complète dans la culture nord-américaine et un environnement académique anglophone.
          </p>
        </div>

        <!-- Stages -->
        <div class="stages-panel fade-up">
          <div class="stages-header">
            <span class="stages-label">Stages réalisés pendant la formation</span>
          </div>
          <div class="stages-list">
            <div
              v-for="(stage, i) in stages"
              :key="stage.company"
              class="stage-item"
              :style="{ transitionDelay: `${i * 60}ms` }"
            >
              <div class="stage-left">
                <div class="stage-icon">
                  <i :class="stage.icon" />
                </div>
                <div class="stage-info">
                  <h4 class="stage-role">{{ stage.role }}</h4>
                  <p class="stage-company">{{ stage.company }} · {{ stage.city }}</p>
                </div>
              </div>
              <div class="stage-right">
                <span class="stage-years">{{ stage.years }}</span>
                <div class="stage-tags">
                  <span v-for="tag in stage.tags" :key="tag" class="tag">{{ tag }}</span>
                </div>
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

const stages = [
  {
    role: "Développeur d'applications mobiles",
    company: 'Niji',
    city: 'Lille',
    type: 'Stage',
    years: 'Mars – Août 2021',
    icon: 'pi pi-mobile',
    description: 'Stage de fin d\'études. Mission sur l\'application Courses U de la Coopérative U, développée en Swift pour iOS.',
    tags: ['Swift', 'iOS', 'Git'],
  },
  {
    role: 'Développeur iOS',
    company: 'Tymate',
    city: 'Lille',
    type: 'Stage',
    years: 'Avr. – Août 2019',
    icon: 'pi pi-server',
    description: 'Développement d\'applications mobiles, dont une application de centralisation de blogs et des solutions digitales pour Sergic.',
    tags: ['Swift', 'iOS', 'Mobile'],
  },
  {
    role: 'Développeur iOS',
    company: 'WAZAPP',
    city: 'Lille',
    type: 'Stage',
    years: 'Juil. – Déc. 2017',
    icon: 'pi pi-code',
    description: 'Application de guidage à vélo pour la Métropole de Lille et plateforme de gestion de fichiers pour Naval Group.',
    tags: ['Swift', 'iOS', 'Mobile'],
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
  document.querySelectorAll('#education .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Diplôme principal ── */
.diploma-card {
  display: grid;
  grid-template-columns: 1fr auto;
  grid-template-rows: auto auto;
  gap: 0.75rem 2rem;
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 2rem;
  margin-bottom: 2rem;
  position: relative;
  overflow: hidden;
  transition: border-color 0.25s ease;
}

.diploma-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  bottom: 0;
  width: 3px;
  background: var(--accent);
  border-radius: 10px 0 0 10px;
}

.diploma-card:hover {
  border-color: rgba(123, 108, 246, 0.3);
}

.diploma-left {
  display: flex;
  align-items: flex-start;
  gap: 1.1rem;
  grid-column: 1;
  grid-row: 1;
}

.diploma-icon {
  width: 44px;
  height: 44px;
  border-radius: 8px;
  background: var(--accent-glow);
  border: 1px solid rgba(123, 108, 246, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 1.1rem;
  flex-shrink: 0;
}

.diploma-info {
  display: flex;
  flex-direction: column;
  gap: 0.2rem;
}

.diploma-badge {
  display: inline-flex;
  padding: 0.1rem 0.5rem;
  border-radius: 3px;
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  background: var(--accent-glow);
  color: var(--accent-light);
  border: 1px solid rgba(123, 108, 246, 0.2);
  width: fit-content;
}

.diploma-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.3;
}

.diploma-school {
  font-size: 0.82rem;
  color: var(--accent-light);
  font-weight: 500;
}

.diploma-right {
  grid-column: 2;
  grid-row: 1;
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.1rem;
  flex-shrink: 0;
}

.diploma-years {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text-secondary);
}

.diploma-duration {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.diploma-desc {
  grid-column: 1 / -1;
  grid-row: 2;
  font-size: 0.875rem;
  color: var(--text-secondary);
  line-height: 1.75;
}

/* ── Secondary grid ── */
.secondary-grid {
  display: grid;
  grid-template-columns: 1fr 1.3fr;
  gap: 1.25rem;
}

/* ── Exchange card ── */
.exchange-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  padding: 1.5rem;
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
  transition: border-color 0.2s ease;
}

.exchange-card:hover {
  border-color: rgba(123, 108, 246, 0.25);
}

.exchange-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-bottom: 0.2rem;
}

.exchange-badge {
  font-size: 0.65rem;
  font-weight: 700;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: #4ade80;
  padding: 0.1rem 0.45rem;
  border-radius: 3px;
  border: 1px solid rgba(74, 222, 128, 0.2);
  background: rgba(74, 222, 128, 0.08);
}

.exchange-year {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.exchange-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--text-primary);
  line-height: 1.3;
}

.exchange-school {
  font-size: 0.82rem;
  color: var(--accent-light);
  font-weight: 500;
}

.exchange-desc {
  font-size: 0.82rem;
  color: var(--text-secondary);
  line-height: 1.65;
  margin-top: 0.25rem;
}

/* ── Stages panel ── */
.stages-panel {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 10px;
  /* pas d'overflow:hidden pour éviter de rogner les contenus */
}

.stages-header {
  padding: 0.85rem 1.25rem;
  background: var(--bg-secondary);
  border-bottom: 1px solid var(--border-subtle);
  border-radius: 10px 10px 0 0;
}

.stages-label {
  font-size: 0.68rem;
  font-weight: 600;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.stages-list {
  display: flex;
  flex-direction: column;
}

.stage-item {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  padding: 1rem 1.25rem;
  border-bottom: 1px solid var(--border-subtle);
  transition: background 0.2s ease;
}

.stage-item:last-child {
  border-bottom: none;
}

.stage-item:hover {
  background: var(--bg-card-hover);
}

.stage-left {
  display: flex;
  align-items: flex-start;
  gap: 0.75rem;
}

.stage-icon {
  width: 30px;
  height: 30px;
  border-radius: 6px;
  background: var(--accent-glow);
  border: 1px solid rgba(123, 108, 246, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 0.75rem;
  flex-shrink: 0;
  margin-top: 2px;
}

.stage-info {
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}

.stage-role {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--text-primary);
  line-height: 1.3;
}

.stage-company {
  font-size: 0.78rem;
  color: var(--accent-light);
  font-weight: 500;
}

.stage-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.4rem;
  flex-shrink: 0;
}

.stage-years {
  font-size: 0.72rem;
  color: var(--text-muted);
  white-space: nowrap;
}

.stage-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.3rem;
  justify-content: flex-end;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .secondary-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 640px) {
  .diploma-card {
    grid-template-columns: 1fr;
    padding: 1.25rem;
  }

  .diploma-left {
    flex-direction: column;
    gap: 0.75rem;
  }

  .diploma-right {
    grid-column: 1;
    grid-row: auto;
    flex-direction: row;
    align-items: center;
    gap: 0.5rem;
  }

  .diploma-desc {
    grid-column: 1;
    grid-row: auto;
  }

  .stage-item {
    flex-direction: column;
    gap: 0.5rem;
  }

  .stage-right {
    align-items: flex-start;
  }

  .stage-tags {
    justify-content: flex-start;
  }

  .stages-header {
    border-radius: 10px 10px 0 0;
  }
}

@media (max-width: 480px) {
  .exchange-card {
    padding: 1.1rem;
  }

  .diploma-card {
    padding: 1rem;
  }
}
</style>
