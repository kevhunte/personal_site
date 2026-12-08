<template>
  <article class="card project">
    <span class="mono-label">{{ project.category }}</span>
    <h3>{{ project.Text }}</h3>
    <p class="blurb">{{ project.Blurb }}</p>
    <div class="tag-list">{{ project.tags.join(' · ') }}</div>
    <div class="links">
      <a v-if="project.URL" class="text-link" :href="project.URL" target="_blank" rel="noopener">Code ↗</a>
      <a v-if="project.hosted" class="text-link" :href="project.hosted" target="_blank" rel="noopener">Live demo ↗</a>
    </div>
  </article>
</template>

<script setup lang="ts">
export interface Project {
  id: number
  Text: string
  Blurb: string
  category: string
  tags: string[]
  URL: string
  hosted: string
}

defineProps<{ project: Project }>()
</script>

<style scoped>
.project {
  display: flex;
  flex-direction: column;
  padding: 1.4rem 1.25rem 1.2rem;
}

h3 {
  font-size: 1.2rem;
  margin: 0.6rem 0 0.75rem;
}

.blurb {
  color: var(--muted);
  font-size: 0.9rem;
  flex: 1;
  margin-bottom: 1.25rem;
}

.links {
  display: flex;
  gap: 1rem;
  font-size: 0.88rem;
  margin-top: 0.75rem;
  padding-top: 0.9rem;
  border-top: 1px solid var(--line);
}
</style>
