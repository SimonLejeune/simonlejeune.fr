<template>
  <div class="app">
    <AppHeader />
    <main>
      <HeroSection />
      <AboutSection />
      <ProjectsSection />
      <ExperienceSection />
      <EducationSection />
      <ContactSection />
    </main>
    <footer class="footer">
      <div class="container footer-inner">
        <div class="footer-left">
          <a href="#hero" class="footer-logo" @click.prevent="scrollTo('hero')">
            <span class="footer-logo-mark">SL</span>
          </a>
          <span class="footer-copy">© {{ new Date().getFullYear() }} Simon Lejeune</span>
        </div>
        <span class="footer-made">Fait avec <span class="heart">♥</span> depuis Lille</span>
        <div class="footer-links">
          <a
            href="https://github.com/simonlejeune"
            target="_blank"
            rel="noopener"
            aria-label="GitHub"
            class="footer-icon-link"
          >
            <i class="pi pi-github" />
          </a>
          <a
            href="https://www.linkedin.com/in/simon-lejeune/"
            target="_blank"
            rel="noopener"
            aria-label="LinkedIn"
            class="footer-icon-link"
          >
            <i class="pi pi-linkedin" />
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup lang="ts">
import AppHeader from './components/AppHeader.vue'
import HeroSection from './components/HeroSection.vue'
import AboutSection from './components/AboutSection.vue'
import ProjectsSection from './components/ProjectsSection.vue'
import ExperienceSection from './components/ExperienceSection.vue'
import EducationSection from './components/EducationSection.vue'
import ContactSection from './components/ContactSection.vue'

function scrollTo(id: string) {
  const el = document.getElementById(id)
  if (el) window.scrollTo({ top: el.offsetTop - 80, behavior: 'smooth' })
}
</script>

<style scoped>
.app {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
}

main {
  flex: 1;
}

/* ── Footer ── */
.footer {
  border-top: 1px solid var(--border-subtle);
  padding: 1.75rem 0;
}

.footer-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 1rem;
}

.footer-left {
  display: flex;
  align-items: center;
  gap: 0.85rem;
}

.footer-logo {
  text-decoration: none;
}

.footer-logo-mark {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 26px;
  border-radius: 5px;
  background: var(--accent);
  color: #fff;
  font-size: 0.6rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  transition: background 0.2s ease;
}

.footer-logo:hover .footer-logo-mark {
  background: var(--accent-light);
}

.footer-copy {
  font-size: 0.78rem;
  color: var(--text-muted);
}

.footer-made {
  font-size: 0.78rem;
  color: var(--text-muted);
}

.heart {
  color: #f87171;
  display: inline-block;
  animation: heartbeat 1.8s ease infinite;
}

@keyframes heartbeat {
  0%, 100% { transform: scale(1); }
  15% { transform: scale(1.3); }
  30% { transform: scale(1); }
  45% { transform: scale(1.2); }
  60% { transform: scale(1); }
}

.footer-links {
  display: flex;
  gap: 0.5rem;
}

.footer-icon-link {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 30px;
  height: 30px;
  border-radius: 6px;
  border: 1px solid var(--border-subtle);
  color: var(--text-muted);
  font-size: 0.85rem;
  transition: color 0.2s ease, border-color 0.2s ease;
}

.footer-icon-link:hover {
  color: var(--text-primary);
  border-color: var(--border);
}

@media (max-width: 640px) {
  .footer-inner {
    flex-direction: column;
    gap: 0.75rem;
    text-align: center;
  }

  .footer-made {
    display: none;
  }
}
</style>
