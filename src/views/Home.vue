<template>
  <div>
    <section class="hero container">
      <div class="hero-copy">
        <span class="eyebrow">Creator. Explorer. Engineer.</span>
        <h1>
          I build <span class="highlight">secure</span>, full&#8209;stack software — from the interface to the cloud.
        </h1>
        <p class="lede">
          Hi, I'm Kevin Hunte. A security&#8209;conscious full&#8209;stack developer who is language and cloud
          agnostic, with an M.S. in Cybersecurity and CompTIA Security+.
        </p>
        <div class="btn-row">
          <router-link to="/services" class="btn btn-primary">Hire me for a project →</router-link>
          <a href="#work" class="btn">See my work</a>
        </div>
      </div>

      <div class="card code-card" aria-hidden="true">
        <div class="code-bar">
          <span class="dot"></span><span class="dot"></span><span class="dot"></span>
          <span class="filename">kevin.ts</span>
        </div>
        <pre><span class="kw">const</span> kevin = {
  role: <span class="str">"Full-Stack Engineer"</span>,
  focus: [<span class="str">"frontend"</span>, <span class="str">"backend"</span>, <span class="str">"cloud"</span>],
  cloud: <span class="str">"AWS"</span>, <span class="cm">// and agnostic</span>
  security: <span class="str">"Security+ · M.S. Cyber"</span>,
  openToFreelance: <span class="kw">true</span>,
};</pre>
      </div>
    </section>

    <div class="toolkit">
      <div class="container toolkit-inner">
        <span class="toolkit-label">// toolkit</span>
        <span v-for="tool in toolkit" :key="tool">{{ tool }}</span>
      </div>
    </div>

    <section id="work" class="section container">
      <div class="section-head">
        <div>
          <span class="eyebrow">01 — Selected work</span>
          <h2 class="section-title">Projects</h2>
        </div>
        <a class="text-link" :href="GITHUB_URL" target="_blank" rel="noopener">All repositories on GitHub →</a>
      </div>
      <div class="project-grid">
        <ProjectCard v-for="p in projects" :key="p.id" :project="p" />
      </div>
    </section>

    <section id="education" class="section container">
      <span class="eyebrow">02 — Credentials</span>
      <h2 class="section-title">Education &amp; certifications</h2>
      <div class="credentials">
        <div v-for="c in credentials" :key="c.title" class="credential">
          <span class="date">{{ c.date }}</span>
          <h3>{{ c.title }}</h3>
          <p>{{ c.detail }}</p>
        </div>
      </div>
    </section>

    <section class="container cta-section">
      <div class="card cta-card">
        <div>
          <h2>Have a project in mind?</h2>
          <p>
            I take on freelance frontend, backend and full&#8209;stack work, from a Shopify storefront to cloud
            integrations. Tell me what you're building.
          </p>
        </div>
        <div class="btn-row">
          <router-link to="/services" class="btn btn-primary">See services &amp; start a project</router-link>
          <a class="btn" :href="LINKEDIN_URL" target="_blank" rel="noopener">Message on LinkedIn</a>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import ProjectCard, { type Project } from '../components/ProjectCard.vue'
import projectData from '../data/projects.json'
import { GITHUB_URL, LINKEDIN_URL } from '../constants'

const projects: Project[] = projectData

const toolkit = ['AWS', 'React', 'React Native', 'Node / Express', 'Python', 'Secure SDLC', 'Algorithms']

const credentials = [
  { date: 'Dec 2021', title: 'M.S. in Cybersecurity', detail: 'New York Institute of Technology' },
  { date: 'Jul 2019', title: 'CompTIA Security+', detail: 'Credential ID ZZQKBKLMZDB41ZCD' },
  {
    date: 'May 2019',
    title: 'B.S.E. Computer Science & Engineering',
    detail: 'University of Connecticut · Cybersecurity concentration'
  }
]
</script>

<style scoped>
.hero {
  display: grid;
  grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr);
  gap: 3.5rem;
  align-items: center;
  padding-top: 4.5rem;
  padding-bottom: 4.5rem;
}

h1 {
  font-size: clamp(2.4rem, 5.5vw, 3.4rem);
  margin-bottom: 1.5rem;
}

.lede {
  margin-bottom: 1.75rem;
}

.code-card {
  overflow: hidden;
}

.code-bar {
  display: flex;
  align-items: center;
  gap: 6px;
  padding: 0.7rem 1rem;
  border-bottom: 1px solid var(--line);
}

.dot {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: var(--line);
}

.filename {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--muted);
  margin-left: 0.75rem;
}

pre {
  margin: 0;
  padding: 1.25rem 1rem 1.5rem;
  font: 0.8rem/1.75 var(--font-mono);
  overflow-x: auto;
}

.kw,
.str {
  color: var(--code-string);
}

.cm {
  color: var(--code-comment);
}

.toolkit {
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line);
}

.toolkit-inner {
  display: flex;
  flex-wrap: wrap;
  gap: 0.75rem 1.75rem;
  padding-top: 1.4rem;
  padding-bottom: 1.4rem;
  font-family: var(--font-mono);
  font-size: 0.8rem;
}

.toolkit-label {
  color: var(--muted);
}

.section-head {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  flex-wrap: wrap;
  gap: 1rem;
  margin-bottom: 1.75rem;
}

.section-head .text-link {
  font-size: 0.9rem;
}

.project-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

/* A lone card on the last row spans the full width */
.project-grid > :last-child:nth-child(3n + 1) {
  grid-column: 1 / -1;
}

.credentials {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
  margin-top: 2rem;
}

.credential {
  border-top: 1.5px solid var(--line);
  padding-top: 0.9rem;
}

.credential:first-child {
  border-top-color: var(--accent);
}

.date {
  font-family: var(--font-mono);
  font-size: 0.75rem;
  color: var(--muted);
}

.credential h3 {
  font-size: 1.05rem;
  margin: 0.3rem 0 0.2rem;
}

.credential p {
  font-size: 0.85rem;
  color: var(--muted);
}

.cta-section {
  padding-bottom: 4rem;
}

.cta-card {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 2rem;
  padding: 2.5rem;
}

.cta-card h2 {
  font-size: 1.75rem;
  margin-bottom: 0.6rem;
}

.cta-card p {
  color: var(--muted);
  max-width: 28rem;
}

.cta-card .btn-row {
  flex-shrink: 0;
}

@media (max-width: 900px) {
  .hero {
    grid-template-columns: minmax(0, 1fr);
    gap: 2.5rem;
  }

  .project-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }

  .project-grid > :last-child:nth-child(3n + 1) {
    grid-column: auto;
  }

  .project-grid > :last-child:nth-child(2n + 1) {
    grid-column: 1 / -1;
  }

  .cta-card {
    flex-direction: column;
    align-items: flex-start;
  }
}

@media (max-width: 720px) {
  .hero {
    padding-top: 3rem;
    padding-bottom: 3rem;
  }

  .project-grid,
  .credentials {
    grid-template-columns: minmax(0, 1fr);
  }

  .cta-card {
    padding: 1.75rem;
  }
}
</style>
