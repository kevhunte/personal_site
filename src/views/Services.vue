<template>
  <div>
    <section class="hero container">
      <span class="eyebrow">Freelance development</span>
      <h1>Software built right the first time, and built to stay <span class="highlight">secure</span>.</h1>
      <p class="lede">
        Whether you need a storefront that converts, an API that scales, or both working together, you get one
        engineer who owns it end to end, with security built in from day one.
      </p>
      <div class="btn-row">
        <a class="btn btn-primary" :href="LINKEDIN_URL" target="_blank" rel="noopener">Tell me about your project →</a>
        <a href="#services" class="btn">Compare services</a>
      </div>
      <ul class="badges">
        <li v-for="b in badges" :key="b"><span class="check">✓</span> {{ b }}</li>
      </ul>
      <p class="note">
        Reach out with a LinkedIn direct message titled <code>Freelance Development Opportunity</code>.
      </p>
    </section>

    <section id="services" class="container services">
      <span class="eyebrow">01 — Services</span>
      <h2 class="section-title">Pick the level of help you need</h2>
      <div class="tiers">
        <article v-for="t in tiers" :key="t.name" :class="['card', 'tier', { featured: t.featured }]">
          <div class="tier-top">
            <span class="mono-label">{{ t.label }}</span>
            <span v-if="t.featured" class="pill">Most complete</span>
          </div>
          <h3>{{ t.name }}</h3>
          <p class="tier-desc">{{ t.description }}</p>
          <ul class="tier-list">
            <li v-for="item in t.items" :key="item">{{ item }}</li>
          </ul>
          <a
            :class="['btn', 'tier-btn', { 'btn-primary': t.featured }]"
            :href="LINKEDIN_URL"
            target="_blank"
            rel="noopener"
          >
            Choose {{ t.name }}
          </a>
        </article>
      </div>
    </section>

    <section class="process">
      <div class="container">
        <span class="eyebrow">02 — How it works</span>
        <h2 class="section-title">From first message to launch</h2>
        <ol class="steps">
          <li>
            <span class="step-num">01</span>
            <h3>Share the idea</h3>
            <p>
              Send a LinkedIn message titled <code>Freelance Development Opportunity</code> with your goals, timeline
              and budget.
            </p>
          </li>
          <li v-for="(s, i) in steps" :key="s.title">
            <span class="step-num">0{{ i + 2 }}</span>
            <h3>{{ s.title }}</h3>
            <p>{{ s.text }}</p>
          </li>
        </ol>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import { LINKEDIN_URL } from '../constants'

const badges = ['M.S. Cybersecurity', 'CompTIA Security+', 'Language & cloud agnostic']

const tiers = [
  {
    label: 'Tier 1',
    name: 'Frontend',
    description: 'Shopify, WordPress and self‑hosted sites that look sharp and load fast.',
    items: ['Store and site builds or redesigns', 'Theme and plugin customization', 'Responsive, accessible UI'],
    featured: false
  },
  {
    label: 'Tier 2',
    name: 'Backend',
    description: 'Core business logic enhancements and cloud infrastructure integration.',
    items: ['APIs and business logic', 'Cloud integration (Azure and others)', 'Security review of what exists'],
    featured: false
  },
  {
    label: 'Tier 3',
    name: 'Full stack',
    description: 'Client and server side enhancements: everything in Tiers 1 and 2, delivered as one product.',
    items: ['End‑to‑end features and new apps', 'One point of contact, front to back', 'Secure deployment and handoff'],
    featured: true
  }
]

const steps = [
  { title: 'Scope & quote', text: 'A short call, then a clear plan with a fixed quote.' },
  { title: 'Build in the open', text: 'Regular check‑ins and previews so there are no surprises.' },
  { title: 'Launch & hand off', text: 'Secure deploy, documentation, and support after go‑live.' }
]
</script>

<style scoped>
.hero {
  padding-top: 4.5rem;
  padding-bottom: 4rem;
}

h1 {
  font-size: clamp(2.2rem, 5vw, 3rem);
  max-width: 36rem;
  margin-bottom: 1.25rem;
}

.lede {
  margin-bottom: 1.75rem;
}

.badges {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem 1.75rem;
  list-style: none;
  padding: 0;
  margin: 2rem 0 0;
  font-size: 0.88rem;
}

.check {
  color: var(--accent);
}

.note {
  margin-top: 1rem;
  font-size: 0.88rem;
  color: var(--muted);
}

.services {
  padding-bottom: 5rem;
}

.tiers {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 1rem;
  margin-top: 1.75rem;
}

.tier {
  display: flex;
  flex-direction: column;
  padding: 1.5rem 1.4rem;
}

.tier.featured {
  grid-column: 1 / -1;
}

.tier-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.pill {
  background: var(--highlight);
  color: var(--highlight-ink);
  border: 1.5px solid var(--highlight-ink);
  border-radius: 999px;
  padding: 0.1rem 0.6rem;
  font-size: 0.72rem;
  font-weight: 600;
}

.tier h3 {
  font-size: 1.3rem;
  margin: 0.9rem 0 0.75rem;
}

.tier-desc {
  font-size: 0.9rem;
  color: var(--muted);
}

.tier-list {
  flex: 1;
  margin: 1rem 0 1.25rem;
  padding-left: 1.1rem;
  font-size: 0.88rem;
}

.tier-list li + li {
  margin-top: 0.3rem;
}

.tier-btn:hover {
  transform: none;
  box-shadow: none;
  filter: brightness(0.96);
}

.process {
  background: var(--bg-alt);
  border-top: 1px solid var(--line);
  padding: 3.5rem 0 4rem;
}

.steps {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 2rem;
  list-style: none;
  padding: 0;
  margin: 1.75rem 0 0;
}

.step-num {
  font-family: var(--font-mono);
  font-size: 1.4rem;
  color: var(--accent);
}

.steps h3 {
  font-family: var(--font-body);
  font-size: 1rem;
  letter-spacing: 0;
  margin: 0.6rem 0 0.4rem;
}

.steps p {
  font-size: 0.85rem;
  color: var(--muted);
}

@media (max-width: 900px) {
  .steps {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 720px) {
  .hero {
    padding-top: 3rem;
    padding-bottom: 3rem;
  }

  .tiers,
  .steps {
    grid-template-columns: minmax(0, 1fr);
  }
}
</style>
