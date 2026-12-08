<template>
  <footer class="footer">
    <div class="container footer-inner">
      <span>&copy; {{ year }} Kevin Hunte</span>
      <nav class="footer-links">
        <a :href="GITHUB_URL" target="_blank" rel="noopener">GitHub</a>
        <a :href="LINKEDIN_URL" target="_blank" rel="noopener">LinkedIn</a>
      </nav>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { GITHUB_URL, LINKEDIN_URL } from '../constants'

const year = new Date().getFullYear()
</script>

<style scoped>
.footer {
  border-top: 1px solid var(--line);
  padding: 1.5rem 0 3rem;
  font-size: 0.85rem;
  color: var(--muted);
}

.footer-inner {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  flex-wrap: wrap;
}

.footer-links {
  display: flex;
  gap: 1.25rem;
}

.footer-links a:hover {
  color: var(--ink);
}
</style>
