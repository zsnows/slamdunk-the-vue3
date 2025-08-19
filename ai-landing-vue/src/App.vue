<script setup>
import NavBar from './components/NavBar.vue'
import HeroSection from './components/HeroSection.vue'
import FeaturesGrid from './components/FeaturesGrid.vue'
import ChatDemo from './components/ChatDemo.vue'
import PricingSection from './components/PricingSection.vue'
import CTASection from './components/CTASection.vue'
import FooterBar from './components/FooterBar.vue'
</script>

<template>
  <NavBar />
  <main>
    <HeroSection />
    <section class="container" style="margin-top: 56px;">
      <FeaturesGrid />
    </section>
    <section class="container" style="margin-top: 56px;">
      <ChatDemo />
    </section>
    <section class="container" style="margin-top: 56px;">
      <PricingSection />
    </section>
    <section class="container" style="margin: 80px auto;">
      <CTASection />
    </section>
  </main>
  <FooterBar />
  
</template>

<style scoped>
main {
  display: block;
}
</style>
