<template>
  <Navigation />
  <main>
    <router-view />
  </main>
  <SiteFooter />
</template>

<script setup lang="ts">
import Navigation from './components/Navigation.vue'
import SiteFooter from './components/SiteFooter.vue'
</script>
