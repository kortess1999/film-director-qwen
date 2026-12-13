<script setup>
import HeroSection from './components/HeroSection.vue'
import PortfolioSection from './components/PortfolioSection.vue'
import ContactSection from './components/ContactSection.vue'
import FooterSection from './components/FooterSection.vue'
</script>

<template>
  <div id="app-root">
    <HeroSection />
    <PortfolioSection />
    <ContactSection />
    <FooterSection />
  </div>
</template>

<style scoped>
#app-root {
  overflow-x: hidden;
}
</style>
