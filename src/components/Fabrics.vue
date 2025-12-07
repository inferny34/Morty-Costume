<template>
  <section id="matieres" class="py-20 bg-secondary/20">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row gap-12 items-center">
        
        <!-- Content -->
        <div class="w-full md:w-1/3">
          <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">Textiles Nobles</h3>
          <h2 class="text-4xl font-serif font-bold text-primary mb-6">Matières d'Exception</h2>
          <p class="text-gray-600 mb-8 leading-relaxed">
            Nous parcourons le monde pour sélectionner les étoffes les plus précieuses. 
            De la douceur du cachemire à la robustesse des laines anglaises, chaque mètre de tissu 
            est choisi pour sa main, son tombé et sa durabilité.
          </p>
          <ul class="space-y-4">
            <li v-for="fabric in fabrics" :key="fabric.name" class="flex items-center space-x-4">
              <span class="w-2 h-2 rounded-full bg-accent"></span>
              <span class="text-charcoal font-medium font-serif">{{ fabric.name }}</span>
            </li>
          </ul>
        </div>
        
        <!-- Grid Images -->
        <div class="w-full md:w-2/3 grid grid-cols-2 gap-4 md:gap-6">
          <div v-for="(fabric, index) in fabrics" :key="index" class="relative group overflow-hidden aspect-square rounded-xl shadow-lg border border-white/20">
            <img 
              :src="fabric.image" 
              :alt="fabric.name" 
              class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110"
            />
            <div class="absolute inset-0 bg-black/10 group-hover:bg-black/0 transition-colors duration-300"></div>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const fabrics = [
  { name: "Laine Mérinos Scabal", image: "/laine-scabal.jpg" },
  { name: "Cachemire Italien", image: "/Cachemire-italien.jpg" },
  { name: "Lin Irlandais", image: "/lin-Irlandais.jpg" },
  { name: "Soie Sauvage", image: "/soie-sauvage.jpg" },
]
</script>
