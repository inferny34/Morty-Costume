<template>
  <section id="maison" class="py-20 md:py-32 bg-white overflow-hidden">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row items-center gap-12 md:gap-24">
        
        <!-- Text Content -->
        <div class="w-full md:w-1/2 order-2 md:order-1" v-element-visibility="onVisibility">
          <div class="transition-all duration-1000 transform" 
               :class="[isVisible ? 'opacity-100 translate-x-0' : 'opacity-0 -translate-x-10']">
            <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">La Maison Morty</h3>
            <h2 class="text-4xl md:text-5xl font-serif font-bold text-primary mb-8">
              L'excellence familiale <br> depuis 1987
            </h2>
            <p class="text-gray-600 mb-6 leading-relaxed">
              Fondée il y a près de quatre décennies, la Maison Morty perpétue l'art du tailleur traditionnel. 
              Née d'une passion pour le tissu noble et la coupe parfaite, notre atelier parisien est le gardien 
              d'un savoir-faire unique, transmis de génération en génération.
            </p>
            <p class="text-gray-600 mb-8 leading-relaxed">
              Nous croyons que chaque costume raconte une histoire. La vôtre. C'est pourquoi nous prenons le temps 
              de vous écouter, d'étudier votre posture et de comprendre vos besoins pour créer une pièce qui ne ressemble qu'à vous.
            </p>
            
            <div class="flex items-center space-x-12 mt-12 border-t border-gray-100 pt-8">
              <div>
                <span class="block text-3xl font-serif text-primary mb-1">3</span>
                <span class="text-xs uppercase tracking-wider text-gray-500">Générations</span>
              </div>
              <div>
                <span class="block text-3xl font-serif text-primary mb-1">5000+</span>
                <span class="text-xs uppercase tracking-wider text-gray-500">Créations</span>
              </div>
              <div>
                <span class="block text-3xl font-serif text-primary mb-1">100%</span>
                <span class="text-xs uppercase tracking-wider text-gray-500">Fait Main</span>
              </div>
            </div>
          </div>
        </div>

        <!-- Image -->
        <div class="w-full md:w-1/2 order-1 md:order-2 relative" v-element-visibility="onImageVisibility">
          <div class="relative z-10 overflow-hidden transition-all duration-1000 transform delay-300 shadow-2xl"
               :class="[isImageVisible ? 'opacity-100 translate-y-0' : 'opacity-0 translate-y-10']">
            <img 
              src="https://images.unsplash.com/photo-1617137968427-85924c800a22?ixlib=rb-1.2.1&auto=format&fit=crop&w=1000&q=80" 
              alt="Atelier Morty Costume" 
              class="w-full h-auto object-cover hover:scale-105 transition-transform duration-700"
            />
          </div>
          <!-- Decorative element -->
          <div class="absolute -bottom-10 -right-10 w-full h-full border border-accent/30 -z-10 hidden md:block"></div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { vElementVisibility } from '@vueuse/components'

const isVisible = ref(false)
const isImageVisible = ref(false)

const onVisibility = (state: boolean) => {
  if (state) isVisible.value = true
}

const onImageVisibility = (state: boolean) => {
  if (state) isImageVisible.value = true
}
</script>
