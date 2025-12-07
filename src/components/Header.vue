<template>
  <header 
    class="fixed w-full z-50 transition-all duration-300"
    :class="[isScrolled ? 'bg-white/95 backdrop-blur-sm shadow-md py-4' : 'bg-transparent py-6']"
  >
    <div class="container mx-auto px-6 flex justify-between items-center">
      <a href="#" class="text-2xl font-serif font-bold tracking-wider" :class="[isScrolled ? 'text-primary' : 'text-white']">
        MORTY COSTUME
      </a>

      <!-- Desktop Menu -->
      <nav class="hidden md:flex space-x-8">
        <a v-for="item in menuItems" 
           :key="item.name" 
           :href="item.href"
           class="text-sm uppercase tracking-widest hover:text-accent transition-colors duration-300"
           :class="[isScrolled ? 'text-charcoal' : 'text-white/90']"
        >
          {{ item.name }}
        </a>
      </nav>

      <!-- Mobile Menu Button -->
      <button @click="isMenuOpen = !isMenuOpen" class="md:hidden focus:outline-none">
        <component :is="isMenuOpen ? X : Menu" class="w-6 h-6" :class="[isScrolled ? 'text-charcoal' : 'text-white']" />
      </button>
    </div>

    <!-- Mobile Menu Overlay -->
    <Transition
      enter-active-class="transition duration-300 ease-out"
      enter-from-class="opacity-0 -translate-y-4"
      enter-to-class="opacity-100 translate-y-0"
      leave-active-class="transition duration-200 ease-in"
      leave-from-class="opacity-100 translate-y-0"
      leave-to-class="opacity-0 -translate-y-4"
    >
      <div v-if="isMenuOpen" class="absolute top-full left-0 w-full bg-white shadow-lg md:hidden">
        <div class="flex flex-col py-4 px-6 space-y-4">
          <a v-for="item in menuItems" 
             :key="item.name" 
             :href="item.href"
             @click="isMenuOpen = false"
             class="text-charcoal hover:text-accent uppercase tracking-widest text-sm"
          >
            {{ item.name }}
          </a>
        </div>
      </div>
    </Transition>
  </header>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { Menu, X } from 'lucide-vue-next'

const isScrolled = ref(false)
const isMenuOpen = ref(false)

const menuItems = [
  { name: 'Maison', href: '#maison' },
  { name: 'Savoir-Faire', href: '#savoir-faire' },
  { name: 'Collections', href: '#collections' },
  { name: 'Sur-Mesure', href: '#sur-mesure' },
  { name: 'Contact', href: '#contact' },
]

const handleScroll = () => {
  isScrolled.value = window.scrollY > 50
}

onMounted(() => {
  window.addEventListener('scroll', handleScroll)
})

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll)
})
</script>
