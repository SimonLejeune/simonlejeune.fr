<template>
  <section id="contact">
    <div class="container">
      <div class="section-eyebrow">
        <span class="section-number">05</span>
        <span class="section-rule" />
        <span class="section-label">Contact</span>
      </div>

      <div class="contact-hero fade-up">
        <h2 class="contact-headline">
          Travaillons<br /><em>ensemble.</em>
        </h2>
        <p class="contact-tagline">
          Vous cherchez un développeur pour un projet, une mission freelance
          ou simplement échanger sur la tech ? Je réponds généralement sous 24–48h.
        </p>
      </div>

      <div class="contact-layout">
        <div class="contact-left fade-up">
          <div class="contact-links">
            <a
              v-for="link in socialLinks"
              :key="link.label"
              :href="link.url"
              target="_blank"
              rel="noopener"
              class="social-link"
            >
              <div class="social-icon-wrap">
                <i :class="link.icon" />
              </div>
              <div class="social-info">
                <span class="social-label">{{ link.label }}</span>
                <span class="social-value">{{ link.value }}</span>
              </div>
              <i class="pi pi-arrow-up-right social-arrow" />
            </a>
          </div>
        </div>

        <form
          class="contact-form fade-up"
          @submit.prevent="handleSubmit"
          novalidate
        >
          <div class="form-row">
            <div class="form-group">
              <label for="name">Nom</label>
              <input
                id="name"
                v-model="form.name"
                type="text"
                placeholder="Jean Dupont"
                :class="{ error: errors.name }"
                @blur="validate('name')"
              />
              <span v-if="errors.name" class="field-error">{{ errors.name }}</span>
            </div>

            <div class="form-group">
              <label for="email">Email</label>
              <input
                id="email"
                v-model="form.email"
                type="email"
                placeholder="jean@example.com"
                :class="{ error: errors.email }"
                @blur="validate('email')"
              />
              <span v-if="errors.email" class="field-error">{{ errors.email }}</span>
            </div>
          </div>

          <div class="form-group">
            <label for="message">Message</label>
            <textarea
              id="message"
              v-model="form.message"
              placeholder="Décrivez votre projet, vos besoins…"
              rows="5"
              :class="{ error: errors.message }"
              @blur="validate('message')"
            />
            <span v-if="errors.message" class="field-error">{{ errors.message }}</span>
          </div>

          <div class="form-footer">
            <button type="submit" class="btn-submit" :disabled="loading || sent">
              <template v-if="!loading && !sent">
                <span>Envoyer le message</span>
                <i class="pi pi-send" />
              </template>
              <template v-else-if="loading">
                <span>Envoi en cours…</span>
                <i class="pi pi-spin pi-spinner" />
              </template>
              <template v-else>
                <span>Message envoyé !</span>
                <i class="pi pi-check" />
              </template>
            </button>
          </div>
        </form>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, reactive, onMounted } from 'vue'

const socialLinks = [
  {
    label: 'GitHub',
    value: '@simonlejeune',
    icon: 'pi pi-github',
    url: 'https://github.com/simonlejeune',
  },
  {
    label: 'LinkedIn',
    value: 'Simon Lejeune',
    icon: 'pi pi-linkedin',
    url: 'https://www.linkedin.com/in/simon-lejeune/',
  },
  {
    label: 'Email',
    value: 'simon.lejeune@epitech.eu',
    icon: 'pi pi-envelope',
    url: 'mailto:simon.lejeune@epitech.eu',
  },
]

const form = reactive({ name: '', email: '', message: '' })
const errors = reactive({ name: '', email: '', message: '' })
const loading = ref(false)
const sent = ref(false)

function validate(field: keyof typeof form) {
  if (field === 'name') {
    errors.name = form.name.trim() ? '' : 'Le nom est requis.'
  }
  if (field === 'email') {
    if (!form.email.trim()) errors.email = "L'email est requis."
    else if (!/^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(form.email)) errors.email = 'Email invalide.'
    else errors.email = ''
  }
  if (field === 'message') {
    errors.message = form.message.trim().length > 10 ? '' : 'Le message est trop court.'
  }
}

function validateAll() {
  ;(['name', 'email', 'message'] as const).forEach(validate)
  return !errors.name && !errors.email && !errors.message
}

async function handleSubmit() {
  if (!validateAll()) return
  loading.value = true
  await new Promise((r) => setTimeout(r, 1500))
  loading.value = false
  sent.value = true
  Object.assign(form, { name: '', email: '', message: '' })
}

onMounted(() => {
  const observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) entry.target.classList.add('visible')
      })
    },
    { threshold: 0.1 },
  )
  document.querySelectorAll('#contact .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
/* ── Hero contact ── */
.contact-hero {
  margin-bottom: 4rem;
}

.contact-headline {
  font-family: 'DM Serif Display', serif;
  font-size: clamp(3rem, 7vw, 5.5rem);
  font-weight: 400;
  line-height: 1;
  letter-spacing: -0.03em;
  color: var(--text-primary);
  margin-bottom: 1.5rem;
}

.contact-headline em {
  font-style: italic;
  color: var(--accent-light);
}

.contact-tagline {
  font-size: 1rem;
  color: var(--text-secondary);
  line-height: 1.75;
  max-width: 500px;
}

/* ── Layout ── */
.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1.5fr;
  gap: 4rem;
  align-items: start;
}

/* ── Social links ── */
.contact-links {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}

.social-link {
  display: flex;
  align-items: center;
  gap: 1rem;
  padding: 1rem;
  border-radius: 8px;
  border: 1px solid var(--border-subtle);
  background: var(--bg-card);
  text-decoration: none;
  transition: border-color 0.2s ease, background 0.2s ease, transform 0.2s ease;
}

.social-link:hover {
  border-color: rgba(123, 108, 246, 0.3);
  background: var(--bg-card-hover);
  transform: translateX(4px);
}

.social-icon-wrap {
  width: 36px;
  height: 36px;
  border-radius: 7px;
  background: var(--accent-glow);
  border: 1px solid rgba(123, 108, 246, 0.2);
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--accent-light);
  font-size: 0.9rem;
  flex-shrink: 0;
}

.social-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.05rem;
}

.social-label {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--text-primary);
}

.social-value {
  font-size: 0.75rem;
  color: var(--text-muted);
}

.social-arrow {
  font-size: 0.75rem;
  color: var(--text-muted);
  transition: color 0.2s ease;
}

.social-link:hover .social-arrow {
  color: var(--accent-light);
}

/* ── Form ── */
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 1rem;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 0.4rem;
}

label {
  font-size: 0.75rem;
  font-weight: 600;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  color: var(--text-muted);
}

input,
textarea {
  background: var(--bg-card);
  border: 1px solid var(--border);
  border-radius: 6px;
  padding: 0.75rem 0.9rem;
  color: var(--text-primary);
  font-family: 'Inter', sans-serif;
  font-size: 0.9rem;
  outline: none;
  transition: border-color 0.2s ease, background 0.2s ease;
  resize: none;
  width: 100%;
}

input::placeholder,
textarea::placeholder {
  color: var(--text-muted);
}

input:focus,
textarea:focus {
  border-color: var(--accent);
  background: var(--bg-card-hover);
}

input.error,
textarea.error {
  border-color: #f87171;
}

.field-error {
  font-size: 0.72rem;
  color: #f87171;
}

.form-footer {
  display: flex;
  justify-content: flex-end;
}

.btn-submit {
  display: inline-flex;
  align-items: center;
  gap: 0.6rem;
  padding: 0.8rem 1.75rem;
  border-radius: 6px;
  background: var(--text-primary);
  color: var(--bg-primary);
  font-size: 0.875rem;
  font-weight: 600;
  letter-spacing: 0.02em;
  border: none;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  transition: opacity 0.2s ease, transform 0.15s ease;
}

.btn-submit:hover:not(:disabled) {
  opacity: 0.85;
  transform: translateY(-2px);
}

.btn-submit:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .contact-layout {
    grid-template-columns: 1fr;
    gap: 2.5rem;
  }

  .social-link {
    transform: none !important;
  }
}

@media (max-width: 640px) {
  .contact-headline {
    font-size: clamp(2.25rem, 10vw, 3.5rem);
  }

  .form-row {
    grid-template-columns: 1fr;
  }

  .form-footer {
    justify-content: stretch;
  }

  .btn-submit {
    width: 100%;
    justify-content: center;
  }
}

@media (max-width: 480px) {
  input,
  textarea {
    font-size: 1rem;
  }

  .contact-tagline {
    font-size: 0.9rem;
  }

  .social-link {
    padding: 0.85rem;
  }
}
</style>
