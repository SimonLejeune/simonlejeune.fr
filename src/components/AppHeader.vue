<template>
  <header :class="['header', { scrolled: isScrolled }]">
    <div class="header-inner container">
      <a href="#hero" class="logo" @click.prevent="scrollTo('hero')" aria-label="Simon Lejeune — Accueil">
        <span class="logo-mark">SL</span>
        <span class="logo-name">Simon Lejeune</span>
      </a>

      <nav class="nav-desktop" aria-label="Navigation principale">
        <a
          v-for="item in navItems"
          :key="item.id"
          href="#"
          :class="['nav-link', { active: activeSection === item.id }]"
          @click.prevent="scrollTo(item.id)"
        >
          {{ item.label }}
        </a>
      </nav>

      <div class="nav-actions">
        <button
          class="btn-theme"
          @click="toggleTheme"
          :aria-label="isDark ? 'Passer en mode clair' : 'Passer en mode sombre'"
        >
          <i :class="isDark ? 'pi pi-sun' : 'pi pi-moon'" />
        </button>
        <a
          href="#contact"
          class="btn-contact"
          @click.prevent="scrollTo('contact')"
        >
          <span>Contact</span>
          <i class="pi pi-arrow-up-right" />
        </a>
        <button
          class="burger"
          :class="{ open: menuOpen }"
          @click="menuOpen = !menuOpen"
          aria-label="Menu"
        >
          <span /><span /><span />
        </button>
      </div>
    </div>

    <nav :class="['nav-mobile', { open: menuOpen }]" aria-label="Navigation mobile">
      <a
        v-for="item in navItems"
        :key="item.id"
        href="#"
        class="nav-mobile-link"
        @click.prevent="() => { scrollTo(item.id); menuOpen = false }"
      >
        <span class="nav-mobile-num">0{{ navItems.indexOf(item) + 1 }}</span>
        {{ item.label }}
      </a>
    </nav>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { useTheme } from '../composables/useTheme'

const navItems = [
  { id: 'about', label: 'À propos' },
  { id: 'projects', label: 'Projets' },
  { id: 'experience', label: 'Expériences' },
  { id: 'education', label: 'Formations' },
  { id: 'contact', label: 'Contact' },
]

const isScrolled = ref(false)
const activeSection = ref('hero')
const menuOpen = ref(false)
const { isDark, toggle: toggleTheme } = useTheme()

function scrollTo(id: string) {
  const el = document.getElementById(id)
  if (el) {
    const offset = 80
    const top = el.getBoundingClientRect().top + window.scrollY - offset
    window.scrollTo({ top, behavior: 'smooth' })
  }
}

function onScroll() {
  isScrolled.value = window.scrollY > 20

  const sections = ['hero', 'about', 'projects', 'experience', 'education', 'contact']
  for (const id of [...sections].reverse()) {
    const el = document.getElementById(id)
    if (el && window.scrollY >= el.offsetTop - 120) {
      activeSection.value = id
      break
    }
  }
}

onMounted(() => window.addEventListener('scroll', onScroll, { passive: true }))
onUnmounted(() => window.removeEventListener('scroll', onScroll))
</script>

<style scoped>
.header {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  z-index: 100;
  transition: background 0.35s ease, border-color 0.35s ease;
  border-bottom: 1px solid transparent;
}

.header.scrolled {
  background: var(--bg-header);
  backdrop-filter: blur(20px);
  -webkit-backdrop-filter: blur(20px);
  border-bottom-color: var(--border-subtle);
}

.header-inner {
  display: flex;
  align-items: center;
  justify-content: space-between;
  height: 68px;
  gap: 0.5rem;
}

/* ── Logo ── */
.logo {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  text-decoration: none;
}

.logo-mark {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  border-radius: 6px;
  background: var(--accent);
  color: #fff;
  font-size: 0.7rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  flex-shrink: 0;
  transition: background 0.2s ease;
}

.logo:hover .logo-mark {
  background: var(--accent-light);
}

.logo-name {
  font-size: 0.9rem;
  font-weight: 500;
  color: var(--text-primary);
  letter-spacing: -0.01em;
}

/* ── Desktop nav ── */
.nav-desktop {
  display: flex;
  align-items: center;
  gap: 0;
}

.nav-link {
  position: relative;
  padding: 0.4rem 0.85rem;
  font-size: 0.82rem;
  font-weight: 450;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.2s ease;
  letter-spacing: 0.01em;
}

.nav-link::after {
  content: '';
  position: absolute;
  bottom: 0;
  left: 0.85rem;
  right: 0.85rem;
  height: 1px;
  background: var(--accent);
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 0.25s cubic-bezier(0.4, 0, 0.2, 1);
}

.nav-link:hover,
.nav-link.active {
  color: var(--text-primary);
}

.nav-link.active::after,
.nav-link:hover::after {
  transform: scaleX(1);
}

/* ── Actions ── */
.nav-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.btn-theme {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 50%;
  border: 1px solid var(--border);
  background: none;
  color: var(--text-secondary);
  font-size: 0.85rem;
  cursor: pointer;
  transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.btn-theme:hover {
  color: var(--text-primary);
  border-color: var(--text-muted);
  background: var(--bg-secondary);
}

.btn-contact {
  display: flex;
  align-items: center;
  gap: 0.35rem;
  padding: 0.45rem 1rem;
  border-radius: 6px;
  font-size: 0.8rem;
  font-weight: 600;
  letter-spacing: 0.03em;
  background: var(--text-primary);
  color: var(--bg-primary);
  border: none;
  cursor: pointer;
  text-decoration: none;
  transition: opacity 0.2s ease, transform 0.15s ease;
}

.btn-contact:hover {
  opacity: 0.85;
  transform: translateY(-1px);
}

.btn-contact .pi {
  font-size: 0.7rem;
}

/* ── Burger ── */
.burger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 34px;
  height: 34px;
  padding: 7px;
  background: none;
  border: 1px solid var(--border);
  border-radius: 6px;
  cursor: pointer;
}

.burger span {
  display: block;
  height: 1px;
  background: var(--text-secondary);
  border-radius: 1px;
  transition: transform 0.25s ease, opacity 0.25s ease;
}

.burger.open span:nth-child(1) { transform: translateY(6px) rotate(45deg); }
.burger.open span:nth-child(2) { opacity: 0; }
.burger.open span:nth-child(3) { transform: translateY(-6px) rotate(-45deg); }

/* ── Mobile nav ── */
.nav-mobile {
  display: none;
  flex-direction: column;
  padding: 0;
  background: var(--bg-header-solid);
  border-bottom: 1px solid transparent;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.35s ease, padding 0.35s ease, border-color 0.35s ease;
}

.nav-mobile.open {
  max-height: 400px;
  padding: 1rem 0;
  border-bottom-color: var(--border-subtle);
}

.nav-mobile-link {
  display: flex;
  align-items: center;
  gap: 0.85rem;
  padding: 0.7rem 1.5rem;
  font-size: 0.9rem;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.2s ease, background 0.2s ease;
}

.nav-mobile-link:hover {
  color: var(--text-primary);
  background: var(--bg-secondary);
}

.nav-mobile-num {
  font-size: 0.68rem;
  font-weight: 600;
  color: var(--accent);
  letter-spacing: 0.06em;
  min-width: 24px;
}

/* ── Responsive ── */
@media (max-width: 820px) {
  .nav-desktop {
    display: none;
  }

  .burger {
    display: flex;
  }

  .nav-mobile {
    display: flex;
  }
}

@media (max-width: 480px) {
  .logo-name {
    display: none;
  }

  .btn-contact span {
    display: none;
  }

  .btn-contact {
    padding: 0.5rem 0.6rem;
    min-width: 34px;
    justify-content: center;
  }

  .btn-contact .pi {
    font-size: 0.85rem;
  }
}
</style>
