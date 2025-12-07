<template>
  <div class="min-h-screen flex flex-col font-sans text-charcoal bg-white">
    <Header />
    <main class="flex-grow">
      <Hero />
      <Maison />
      <SavoirFaire />
      <Collections />
      <Fabrics />
      <SurMesure />
      <Testimonials />
      <Contact />
    </main>
    <Footer />
  </div>
</template>

<script setup lang="ts">
import Header from './components/Header.vue'
import Hero from './components/Hero.vue'
import Maison from './components/Maison.vue'
import SavoirFaire from './components/SavoirFaire.vue'
import Collections from './components/Collections.vue'
import Fabrics from './components/Fabrics.vue'
import SurMesure from './components/SurMesure.vue'
import Testimonials from './components/Testimonials.vue'
import Contact from './components/Contact.vue'
import Footer from './components/Footer.vue'
</script>
