<template>
  <section id="collections" class="py-20 md:py-32 bg-white">
    <div class="container mx-auto px-6">
      <div class="text-center mb-16">
        <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">Nos Créations</h3>
        <h2 class="text-4xl md:text-5xl font-serif font-bold text-primary mb-8">Collections & Univers</h2>
        
        <!-- Filters -->
        <div class="flex flex-wrap justify-center gap-4 md:gap-8">
          <button 
            v-for="category in categories" 
            :key="category"
            @click="selectedCategory = category"
            class="pb-2 text-sm uppercase tracking-widest transition-all duration-300 border-b-2"
            :class="[selectedCategory === category ? 'border-accent text-primary' : 'border-transparent text-gray-400 hover:text-gray-600']"
          >
            {{ category }}
          </button>
        </div>
      </div>

      <!-- Gallery Grid -->
      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8">
        <TransitionGroup name="fade-scale">
          <div 
            v-for="item in filteredCollections" 
            :key="item.id"
            class="group relative overflow-hidden aspect-[3/4] cursor-pointer"
          >
            <img 
              :src="item.image" 
              :alt="item.title" 
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
            />
            
            <!-- Overlay -->
            <div class="absolute inset-0 bg-primary/20 group-hover:bg-primary/40 transition-colors duration-300"></div>
            
            <!-- Content -->
            <div class="absolute inset-0 flex flex-col justify-end p-8 opacity-0 group-hover:opacity-100 transition-opacity duration-300 transform translate-y-4 group-hover:translate-y-0">
              <span class="text-accent text-xs uppercase tracking-widest mb-2">{{ item.category }}</span>
              <h3 class="text-white text-2xl font-serif mb-2">{{ item.title }}</h3>
              <p class="text-white/80 text-sm font-light">Découvrir la pièce</p>
            </div>
          </div>
        </TransitionGroup>
      </div>
      
      <div class="text-center mt-12">
        <a href="#contact" class="inline-block border border-primary text-primary hover:bg-primary hover:text-white px-8 py-3 uppercase tracking-widest text-sm transition-all duration-300">
          Prendre Rendez-vous
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue'

const categories = ['Tout', 'Business', 'Cérémonie', 'Gala']
const selectedCategory = ref('Tout')

const collections = [
  {
    id: 1,
    title: "Le Classique Navy",
    category: "Business",
    image: "https://images.unsplash.com/photo-1594938291221-94f18cbb5660?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
  },
  {
    id: 2,
    title: "Tuxedo Éternel",
    category: "Cérémonie",
    image: "https://images.unsplash.com/photo-1593030761757-71fae45fa0e7?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
  },
  {
    id: 3,
    title: "Prince de Galles",
    category: "Business",
    image: "https://images.unsplash.com/photo-1617127365659-c47fa864d8bc?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
  },
  {
    id: 4,
    title: "Velours Royal",
    category: "Gala",
    image: "https://images.unsplash.com/photo-1593032465175-481ac7f401a0?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
  },
  {
    id: 5,
    title: "Beige Riviera",
    category: "Cérémonie",
    image: "https://images.unsplash.com/photo-1505022610485-0249ba5b3675?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
  },
  {
    id: 6,
    title: "Gris Anthracite",
    category: "Business",
    image: "https://images.unsplash.com/photo-1594938298603-c8148c4dae35?ixlib=rb-1.2.1&auto=format&fit=crop&w=800&q=80"
  }
]

const filteredCollections = computed(() => {
  if (selectedCategory.value === 'Tout') return collections
  return collections.filter(item => item.category === selectedCategory.value)
})
</script>

<style scoped>
.fade-scale-enter-active,
.fade-scale-leave-active {
  transition: all 0.5s ease;
}

.fade-scale-enter-from,
.fade-scale-leave-to {
  opacity: 0;
  transform: scale(0.95);
}
</style>
