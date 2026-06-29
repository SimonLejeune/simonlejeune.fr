<template>
  <header :class="['header', { scrolled: isScrolled }]">
    <div class="header-inner container">
      <a href="#hero" class="logo" @click.prevent="scrollTo('hero')">
        <div class="logo-mark">SL</div>
        <span class="logo-name">Simon Lejeune</span>
      </a>

      <nav class="nav-desktop">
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
        <a href="#contact" class="btn-contact" @click.prevent="scrollTo('contact')">
          <i class="pi pi-envelope" />
          <span>Contact</span>
        </a>
        <button class="burger" :class="{ open: menuOpen }" @click="menuOpen = !menuOpen" aria-label="Menu">
          <span /><span /><span />
        </button>
      </div>
    </div>

    <nav :class="['nav-mobile', { open: menuOpen }]">
      <a
        v-for="item in navItems"
        :key="item.id"
        href="#"
        class="nav-mobile-link"
        @click.prevent="() => { scrollTo(item.id); menuOpen = false }"
      >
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
  transition: background 0.3s ease, border-color 0.3s ease, backdrop-filter 0.3s ease;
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
}

/* Logo */
.logo {
  display: flex;
  align-items: center;
  gap: 0.6rem;
  text-decoration: none;
}

.logo-mark {
  width: 32px;
  height: 32px;
  border-radius: 8px;
  background: var(--gradient-accent);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.7rem;
  font-weight: 800;
  color: #fff;
  letter-spacing: 0.02em;
  flex-shrink: 0;
}

.logo-name {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  letter-spacing: -0.01em;
}

/* Nav desktop */
.nav-desktop {
  display: flex;
  align-items: center;
  gap: 0.15rem;
  background: var(--bg-card);
  border: 1px solid var(--border-subtle);
  border-radius: 999px;
  padding: 0.3rem;
}

.nav-link {
  padding: 0.35rem 0.85rem;
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 500;
  color: var(--text-muted);
  transition: color 0.2s ease, background 0.2s ease;
  text-decoration: none;
  white-space: nowrap;
}

.nav-link:hover {
  color: var(--text-primary);
  background: var(--bg-card-hover);
}

.nav-link.active {
  color: var(--text-primary);
  background: var(--accent-glow);
  color: var(--accent-light);
}

/* Actions */
.nav-actions {
  display: flex;
  align-items: center;
  gap: 0.6rem;
}

.btn-theme {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 34px;
  height: 34px;
  border-radius: 9px;
  border: 1px solid var(--border);
  background: none;
  color: var(--text-muted);
  font-size: 0.85rem;
  cursor: pointer;
  transition: color 0.2s ease, border-color 0.2s ease, background 0.2s ease;
}

.btn-theme:hover {
  color: var(--text-primary);
  border-color: var(--accent);
  background: var(--accent-glow);
}

@media (hover: hover) {
  .btn-theme:hover {
    transform: rotate(15deg);
  }
}

.btn-contact {
  display: flex;
  align-items: center;
  gap: 0.4rem;
  padding: 0.4rem 1rem;
  border-radius: 9px;
  font-size: 0.82rem;
  font-weight: 600;
  background: var(--gradient-accent);
  color: #fff;
  border: none;
  cursor: pointer;
  text-decoration: none;
  box-shadow: 0 2px 12px rgba(124, 106, 247, 0.3);
  transition: transform 0.15s ease, box-shadow 0.2s ease;
}

.btn-contact:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 20px rgba(124, 106, 247, 0.4);
}

.btn-contact .pi {
  font-size: 0.75rem;
}

/* Burger */
.burger {
  display: none;
  flex-direction: column;
  justify-content: center;
  gap: 5px;
  width: 34px;
  height: 34px;
  padding: 6px;
  background: none;
  border: 1px solid var(--border);
  border-radius: 8px;
  cursor: pointer;
}

.burger span {
  display: block;
  height: 1.5px;
  background: var(--text-secondary);
  border-radius: 2px;
  transition: transform 0.25s ease, opacity 0.25s ease;
}

.burger.open span:nth-child(1) { transform: translateY(6.5px) rotate(45deg); }
.burger.open span:nth-child(2) { opacity: 0; }
.burger.open span:nth-child(3) { transform: translateY(-6.5px) rotate(-45deg); }

/* Mobile nav */
.nav-mobile {
  display: none;
  flex-direction: column;
  padding: 0;
  gap: 0.2rem;
  background: var(--bg-header-solid);
  backdrop-filter: blur(20px);
  border-bottom: 1px solid transparent;
  max-height: 0;
  overflow: hidden;
  transition: max-height 0.3s ease, padding 0.3s ease, border-color 0.3s ease;
}

.nav-mobile.open {
  max-height: 400px;
  padding: 0.75rem 1.25rem 1.25rem;
  border-bottom-color: var(--border-subtle);
}

.nav-mobile-link {
  padding: 0.65rem 0.75rem;
  border-radius: 8px;
  font-size: 0.9rem;
  color: var(--text-secondary);
  text-decoration: none;
  transition: color 0.2s ease, background 0.2s ease;
}

.nav-mobile-link:hover {
  color: var(--text-primary);
  background: var(--accent-glow);
}

@media (max-width: 900px) {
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
    padding: 0.5rem 0.65rem;
    min-width: 34px;
    justify-content: center;
  }

  .btn-contact .pi {
    font-size: 0.95rem;
    margin: 0;
  }
}
</style>
