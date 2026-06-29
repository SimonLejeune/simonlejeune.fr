<template>
  <section id="education">
    <div class="container">
      <div class="section-eyebrow">Formations</div>
      <h2 class="section-title">Parcours académique</h2>

      <!-- Diplôme principal -->
      <div class="epitech-card fade-up">
        <div class="epitech-glow" />
        <div class="epitech-top">
          <div class="epitech-left">
            <div class="edu-icon-wrap">
              <i class="pi pi-graduation-cap" />
            </div>
            <div class="epitech-info">
              <span class="edu-badge">Bac+5</span>
              <h3 class="edu-title">Expert en Technologies de l'Information</h3>
              <p class="edu-school">Epitech — European Institute of Technology · Lille</p>
            </div>
          </div>
          <div class="edu-period-block">
            <span class="edu-years">2016 – 2021</span>
            <span class="edu-duration">5 ans</span>
          </div>
        </div>
        <p class="edu-desc">
          À travers des projets concrets et une pédagogie par la pratique,
          Epitech m'a permis d'acquérir une solide maîtrise du développement
          logiciel. Autonomie, résolution de problèmes complexes, travail en
          équipe et innovation technique sont au cœur de cette formation
          d'excellence.
        </p>
      </div>

      <!-- Échange universitaire -->
      <div class="exchange-card fade-up">
        <div class="edu-icon-wrap accent-green">
          <i class="pi pi-globe" />
        </div>
        <div class="exchange-content">
          <div class="exchange-header">
            <div>
              <span class="edu-badge green">Échange universitaire</span>
              <h3 class="edu-title mt">Année académique à l'étranger</h3>
              <p class="edu-school">UQAR — Université du Québec à Rimouski · Lévis, Québec, Canada</p>
            </div>
            <div class="edu-period-block">
              <span class="edu-years">2019</span>
              <span class="edu-duration">1 an</span>
            </div>
          </div>
          <p class="edu-desc">
            Année académique passée au Québec dans le cadre du programme
            d'échange Epitech. Une expérience enrichissante sur le plan humain
            et technique, avec une immersion complète dans la culture
            nord-américaine et un environnement académique anglophone.
          </p>
        </div>
      </div>

      <!-- Stages -->
      <div class="stages-eyebrow fade-up">Stages réalisés pendant la formation</div>

      <div class="stages-grid">
        <div
          v-for="(stage, i) in stages"
          :key="stage.company"
          class="stage-card fade-up"
          :style="{ transitionDelay: `${i * 80}ms` }"
        >
          <div class="stage-top">
            <div class="stage-icon-wrap">
              <i :class="stage.icon" />
            </div>
            <div class="stage-period-block">
              <span class="stage-type">{{ stage.type }}</span>
              <span class="stage-years">{{ stage.years }}</span>
            </div>
          </div>
          <h4 class="stage-role">{{ stage.role }}</h4>
          <p class="stage-company">{{ stage.company }} · {{ stage.city }}</p>
          <p v-if="stage.description" class="stage-desc">{{ stage.description }}</p>
          <div class="stage-tags">
            <span v-for="tag in stage.tags" :key="tag" class="tag">{{ tag }}</span>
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
    role: 'Développeur d\'applications mobiles',
    company: 'Niji',
    city: 'Lille',
    type: 'Stage',
    years: 'Mars – Août 2021',
    icon: 'pi pi-mobile',
    description:
      'Stage de fin d\'études. Mission sur l\'application Courses U de la Coopérative U, développée en Swift pour iOS.',
    tags: ['Swift', 'iOS', 'Git', 'GitLab', 'JIRA'],
  },
  {
    role: 'Développeur iOS',
    company: 'Tymate',
    city: 'Lille',
    type: 'Stage',
    years: 'Avr. – Août 2019',
    icon: 'pi pi-server',
    description:
      'Développement d\'applications mobiles, dont une application de centralisation de blogs et des solutions digitales pour Sergic.',
    tags: ['Swift', 'iOS', 'Mobile'],
  },
  {
    role: 'Développeur iOS',
    company: 'WAZAPP',
    city: 'Lille',
    type: 'Stage',
    years: 'Juil. – Déc. 2017',
    icon: 'pi pi-code',
    description:
      'Application de guidage à vélo pour la Métropole de Lille et plateforme de gestion de fichiers pour Naval Group.',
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
/* ── Shared edu icons ── */
.edu-icon-wrap {
  width: 50px;
  height: 50px;
  border-radius: 14px;
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.25);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 1.2rem;
  flex-shrink: 0;
}

.edu-icon-wrap.accent-green {
  background: var(--accent-green-glow);
  border-color: rgba(74, 222, 128, 0.2);
  color: var(--accent-green);
}

.edu-badge {
  display: inline-flex;
  align-items: center;
  padding: 0.15rem 0.6rem;
  border-radius: 6px;
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.07em;
  text-transform: uppercase;
  background: var(--accent-glow);
  color: var(--accent-light);
  border: 1px solid rgba(124, 106, 247, 0.2);
  width: fit-content;
  margin-bottom: 0.4rem;
}

.edu-badge.green {
  background: var(--accent-green-glow);
  color: var(--accent-green);
  border-color: rgba(74, 222, 128, 0.2);
}

.edu-title {
  font-size: 1.05rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.015em;
  line-height: 1.3;
}

.edu-title.mt {
  margin-top: 0.1rem;
}

.edu-school {
  font-size: 0.85rem;
  color: var(--accent-light);
  font-weight: 500;
  margin-top: 0.2rem;
}

.edu-period-block {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.15rem;
  flex-shrink: 0;
}

.edu-years {
  font-size: 0.875rem;
  font-weight: 700;
  color: var(--text-secondary);
}

.edu-duration {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.edu-desc {
  font-size: 0.875rem;
  color: var(--text-secondary);
  line-height: 1.75;
}

/* ── Epitech card ── */
.epitech-card {
  background: var(--bg-card);
  border: 1px solid rgba(124, 106, 247, 0.2);
  border-radius: 20px;
  padding: 2rem;
  margin-bottom: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
  position: relative;
  overflow: hidden;
  transition: border-color 0.25s ease;
}

.epitech-card::before {
  content: '';
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: var(--gradient-accent);
  border-radius: 20px 20px 0 0;
}

.epitech-card:hover {
  border-color: rgba(124, 106, 247, 0.4);
}

.epitech-glow {
  position: absolute;
  top: -60px;
  right: -60px;
  width: 200px;
  height: 200px;
  background: radial-gradient(ellipse at center, rgba(124, 106, 247, 0.07) 0%, transparent 70%);
  pointer-events: none;
}

.epitech-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1.5rem;
  flex-wrap: wrap;
}

.epitech-left {
  display: flex;
  align-items: flex-start;
  gap: 1rem;
}

.epitech-info {
  display: flex;
  flex-direction: column;
}

/* ── Exchange card ── */
.exchange-card {
  display: flex;
  gap: 1.25rem;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 18px;
  padding: 1.75rem;
  margin-bottom: 3rem;
  align-items: flex-start;
  transition: border-color 0.25s ease;
}

.exchange-card:hover {
  border-color: var(--border-bright);
}

.exchange-content {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.85rem;
}

.exchange-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

/* ── Stages ── */
.stages-eyebrow {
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

.stages-eyebrow::before {
  content: '';
  display: block;
  width: 16px;
  height: 1px;
  background: var(--border-bright);
}

.stages-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1rem;
}

.stage-card {
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 16px;
  padding: 1.25rem;
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  transition: border-color 0.25s ease, transform 0.25s ease, background 0.25s ease;
}

.stage-card:hover {
  border-color: var(--border-bright);
  background: var(--bg-card-hover);
  transform: translateY(-3px);
}

.stage-top {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  gap: 0.5rem;
}

.stage-icon-wrap {
  width: 36px;
  height: 36px;
  border-radius: 9px;
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.18);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 0.85rem;
  flex-shrink: 0;
}

.stage-period-block {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 0.05rem;
}

.stage-type {
  font-size: 0.62rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--text-muted);
}

.stage-years {
  font-size: 0.72rem;
  color: var(--text-muted);
}

.stage-role {
  font-size: 0.95rem;
  font-weight: 700;
  color: var(--text-primary);
  letter-spacing: -0.01em;
  line-height: 1.3;
}

.stage-company {
  font-size: 0.8rem;
  color: var(--accent-light);
  font-weight: 500;
}

.stage-desc {
  font-size: 0.8rem;
  color: var(--text-secondary);
  line-height: 1.6;
  flex: 1;
}

.stage-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.35rem;
  margin-top: 0.2rem;
}

/* ── Responsive ── */
@media (max-width: 768px) {
  .epitech-top {
    flex-direction: column;
    gap: 1rem;
  }

  .edu-period-block {
    align-items: flex-start;
    flex-direction: row;
    gap: 0.5rem;
  }

  .exchange-card {
    flex-direction: column;
    padding: 1.25rem;
  }

  .exchange-header {
    flex-direction: column;
    gap: 0.5rem;
  }

  .stages-grid {
    grid-template-columns: 1fr;
  }

  .stage-card:hover {
    transform: none;
  }
}

@media (max-width: 480px) {
  .epitech-left {
    flex-direction: column;
    gap: 0.75rem;
  }
}
</style>
