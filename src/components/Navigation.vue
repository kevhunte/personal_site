<template>
  <header class="nav">
    <div class="container nav-inner">
      <router-link to="/" class="wordmark">kevin.hunte</router-link>

      <nav :class="['nav-links', { open: isMenuOpen }]" @click="isMenuOpen = false">
        <router-link :to="{ path: '/', hash: '#work' }">Work</router-link>
        <router-link :to="{ path: '/', hash: '#education' }">Education</router-link>
        <router-link to="/services" :class="{ active: isServices }">Freelance</router-link>
      </nav>

      <div class="nav-actions">
        <button
          class="icon-btn"
          type="button"
          :aria-label="isDark ? 'Switch to light theme' : 'Switch to dark theme'"
          @click="toggleTheme"
        >
          <svg v-if="isDark" viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <circle cx="12" cy="12" r="4" />
            <path d="M12 2v2M12 20v2M4.9 4.9l1.4 1.4M17.7 17.7l1.4 1.4M2 12h2M20 12h2M4.9 19.1l1.4-1.4M17.7 6.3l1.4-1.4" />
          </svg>
          <svg v-else viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 12.8A9 9 0 1 1 11.2 3a7 7 0 0 0 9.8 9.8z" />
          </svg>
        </button>
        <a class="btn btn-primary cta" :href="LINKEDIN_URL" target="_blank" rel="noopener">
          {{ isServices ? 'Start a project' : 'Get in touch' }}
        </a>
        <button
          class="icon-btn menu-btn"
          type="button"
          aria-label="Toggle menu"
          :aria-expanded="isMenuOpen"
          @click="isMenuOpen = !isMenuOpen"
        >
          <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round">
            <path d="M4 7h16M4 12h16M4 17h16" />
          </svg>
        </button>
      </div>
    </div>
  </header>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { useRoute } from 'vue-router'
import { LINKEDIN_URL } from '../constants'

const route = useRoute()
const isServices = computed(() => route.path === '/services')
const isMenuOpen = ref(false)
const isDark = ref(document.documentElement.dataset.theme === 'dark')

function toggleTheme() {
  isDark.value = !isDark.value
  const theme = isDark.value ? 'dark' : 'light'
  document.documentElement.dataset.theme = theme
  localStorage.setItem('theme', theme)
}
</script>

<style scoped>
.nav {
  position: sticky;
  top: 0;
  z-index: 10;
  background: var(--bg);
  border-bottom: var(--border);
}

.nav-inner {
  display: flex;
  align-items: center;
  height: 64px;
  gap: 1.5rem;
}

.wordmark {
  font-family: var(--font-mono);
  font-weight: 500;
  font-size: 0.95rem;
  margin-right: auto;
}

.nav-links {
  display: flex;
  gap: 1.5rem;
  font-size: 0.9rem;
}

.nav-links a {
  color: var(--muted);
}

.nav-links a:hover,
.nav-links a.active {
  color: var(--ink);
}

.nav-actions {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.icon-btn {
  display: inline-grid;
  place-items: center;
  width: 38px;
  height: 38px;
  border: var(--border);
  border-radius: 8px;
  background: var(--surface);
  color: var(--ink);
  cursor: pointer;
}

.cta {
  padding: 0.5rem 0.9rem;
  font-size: 0.88rem;
}

.menu-btn {
  display: none;
}

@media (max-width: 720px) {
  .menu-btn {
    display: inline-grid;
  }

  .cta {
    display: none;
  }

  .nav-links {
    display: none;
    position: absolute;
    top: 64px;
    left: 0;
    right: 0;
    flex-direction: column;
    gap: 0;
    background: var(--bg);
    border-bottom: var(--border);
  }

  .nav-links.open {
    display: flex;
  }

  .nav-links a {
    padding: 0.9rem 1.5rem;
    border-top: 1px solid var(--line);
  }
}
</style>
