<template>
  <section class="relative h-screen overflow-hidden flex items-center justify-center">
    <!-- Parallax Background -->
    <div 
      class="absolute inset-0 bg-cover bg-center z-0"
      :style="{ 
        backgroundImage: `url('https://images.unsplash.com/photo-1507679799987-c73779587ccf?ixlib=rb-1.2.1&auto=format&fit=crop&w=1950&q=80')`,
        transform: `translateY(${scrollY * 0.5}px)`
      }"
    >
      <div class="absolute inset-0 bg-black/40"></div>
    </div>

    <!-- Content -->
    <div class="relative z-10 text-center px-4 max-w-4xl mx-auto text-white">
      <h2 class="text-sm md:text-base uppercase tracking-[0.2em] mb-4 opacity-90 animate-fade-in-up">
        L'élégance sur mesure depuis 1987
      </h2>
      <h1 class="text-5xl md:text-7xl font-serif font-bold mb-6 leading-tight animate-fade-in-up delay-100">
        L'Art du Costume <br/> d'Exception
      </h1>
      <p class="text-lg md:text-xl font-light opacity-90 mb-10 max-w-2xl mx-auto animate-fade-in-up delay-200">
        Une tradition artisanale française au service de votre excellence.
        Chaque pièce est une œuvre unique, façonnée pour vous.
      </p>
      
      <a href="#collections" 
         class="inline-block border border-white px-8 py-3 text-sm uppercase tracking-widest hover:bg-white hover:text-primary transition-all duration-300 animate-fade-in-up delay-300"
      >
        Découvrir nos créations
      </a>
    </div>

    <!-- Scroll Indicator -->
    <div class="absolute bottom-10 left-1/2 -translate-x-1/2 animate-bounce">
      <svg class="w-6 h-6 text-white opacity-70" fill="none" stroke="currentColor" viewBox="0 0 24 24">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 14l-7 7m0 0l-7-7m7 7V3"></path>
      </svg>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'

const scrollY = ref(0)

const handleScroll = () => {
  scrollY.value = window.scrollY
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>
.delay-100 { animation-delay: 100ms; }
.delay-200 { animation-delay: 200ms; }
.delay-300 { animation-delay: 300ms; }

.animate-fade-in-up {
  animation: fadeInUp 1s ease-out forwards;
  opacity: 0;
  transform: translateY(20px);
}

@keyframes fadeInUp {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
</style>
