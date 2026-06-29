<template>
  <section id="contact">
    <div class="container">
      <div class="section-eyebrow">Contact</div>
      <h2 class="section-title">Parlons de votre projet</h2>

      <div class="contact-layout">
        <!-- Left: intro + social links -->
        <div class="contact-left fade-up">
          <p class="contact-text">
            Vous cherchez un développeur pour un projet, une mission freelance
            ou simplement échanger sur la tech ? N'hésitez pas à me contacter,
            je réponds généralement sous 24–48h.
          </p>

          <div class="social-links">
            <a
              v-for="link in socialLinks"
              :key="link.label"
              :href="link.url"
              target="_blank"
              rel="noopener"
              class="social-link"
            >
              <div class="social-icon-wrap" :class="link.accent">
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

        <!-- Right: form -->
        <form class="contact-form fade-up" @submit.prevent="handleSubmit" novalidate>
          <div class="form-row">
            <div class="form-group">
              <label for="name">Votre nom</label>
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
              <label for="email">Votre email</label>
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
            <label for="message">Votre message</label>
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

          <button type="submit" class="btn-submit" :disabled="loading || sent">
            <template v-if="!loading && !sent">
              <i class="pi pi-send" />
              Envoyer le message
            </template>
            <template v-else-if="loading">
              <i class="pi pi-spin pi-spinner" />
              Envoi en cours…
            </template>
            <template v-else>
              <i class="pi pi-check" />
              Message envoyé !
            </template>
          </button>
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
    accent: 'accent-purple',
  },
  {
    label: 'LinkedIn',
    value: 'Simon Lejeune',
    icon: 'pi pi-linkedin',
    url: 'https://www.linkedin.com/in/simon-lejeune/',
    accent: 'accent-blue',
  },
  {
    label: 'Email',
    value: 'simon.lejeune@epitech.eu',
    icon: 'pi pi-envelope',
    url: 'mailto:simon.lejeune@epitech.eu',
    accent: 'accent-warm',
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
    { threshold: 0.08 },
  )
  document.querySelectorAll('#contact .fade-up').forEach((el) => observer.observe(el))
})
</script>

<style scoped>
.contact-layout {
  display: grid;
  grid-template-columns: 1fr 1.3fr;
  gap: 5rem;
  align-items: start;
}

.contact-text {
  font-size: 0.95rem;
  color: var(--text-secondary);
  line-height: 1.8;
  margin-bottom: 2rem;
}

.social-links {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
}

.social-link {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  padding: 0.9rem 1rem;
  border-radius: 14px;
  border: 1px solid var(--border-subtle);
  background: var(--bg-card);
  text-decoration: none;
  transition: border-color 0.2s ease, transform 0.2s ease, background 0.2s ease;
}

.social-link:hover {
  border-color: var(--border-bright);
  background: var(--bg-card-hover);
  transform: translateX(4px);
}

.social-icon-wrap {
  width: 38px;
  height: 38px;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.9rem;
  flex-shrink: 0;
}

.social-icon-wrap.accent-purple {
  background: var(--accent-glow);
  border: 1px solid rgba(124, 106, 247, 0.2);
  color: var(--accent-light);
}

.social-icon-wrap.accent-blue {
  background: rgba(99, 179, 237, 0.1);
  border: 1px solid rgba(99, 179, 237, 0.18);
  color: #90cdf4;
}

.social-icon-wrap.accent-warm {
  background: var(--accent-warm-glow);
  border: 1px solid rgba(251, 146, 60, 0.18);
  color: var(--accent-warm);
}

.social-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 0.1rem;
}

.social-label {
  font-size: 0.82rem;
  font-weight: 600;
  color: var(--text-primary);
}

.social-value {
  font-size: 0.74rem;
  color: var(--text-muted);
}

.social-arrow {
  font-size: 0.7rem;
  color: var(--text-muted);
  transition: color 0.2s ease, transform 0.2s ease;
}

.social-link:hover .social-arrow {
  color: var(--accent-light);
  transform: translate(2px, -2px);
}

/* ── Form ── */
.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1.1rem;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 20px;
  padding: 2rem;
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
  font-size: 0.78rem;
  font-weight: 600;
  color: var(--text-secondary);
}

input,
textarea {
  background: var(--bg-secondary);
  border: 1px solid var(--border);
  border-radius: 10px;
  padding: 0.72rem 0.9rem;
  color: var(--text-primary);
  font-family: 'Inter', sans-serif;
  font-size: 0.875rem;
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
  background: var(--bg-card);
}

input.error,
textarea.error {
  border-color: #f87171;
}

.field-error {
  font-size: 0.72rem;
  color: #f87171;
}

.btn-submit {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  padding: 0.85rem 1.5rem;
  border-radius: 12px;
  background: var(--gradient-accent);
  color: #fff;
  font-size: 0.9rem;
  font-weight: 600;
  border: none;
  cursor: pointer;
  font-family: 'Inter', sans-serif;
  box-shadow: 0 4px 20px rgba(124, 106, 247, 0.3);
  transition: transform 0.15s ease, box-shadow 0.2s ease, opacity 0.2s ease;
}

.btn-submit:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 28px rgba(124, 106, 247, 0.4);
}

.btn-submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}

/* ── Responsive ── */
@media (max-width: 900px) {
  .contact-layout {
    grid-template-columns: 1fr;
    gap: 3rem;
  }

  .social-link:hover {
    transform: none;
  }
}

@media (max-width: 600px) {
  .form-row {
    grid-template-columns: 1fr;
  }

  .contact-form {
    padding: 1.25rem;
  }
}

@media (max-width: 480px) {
  .btn-submit {
    width: 100%;
    padding: 0.9rem;
  }

  input,
  textarea {
    font-size: 1rem;
  }
}
</style>
