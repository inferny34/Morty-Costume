<template>
  <section id="savoir-faire" class="py-20 md:py-32 bg-secondary/30">
    <div class="container mx-auto px-6">
      <div class="text-center max-w-3xl mx-auto mb-20">
        <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">Notre Processus</h3>
        <h2 class="text-4xl md:text-5xl font-serif font-bold text-primary mb-6">L'Art du Sur-Mesure</h2>
        <p class="text-gray-600">
          De la première rencontre à la livraison finale, découvrez les étapes de création de votre costume exceptionnel.
        </p>
      </div>

      <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-8 md:gap-12">
        <div 
          v-for="(step, index) in steps" 
          :key="index"
          class="group bg-white p-10 shadow-sm hover:shadow-xl transition-all duration-300 relative overflow-hidden"
        >
          <!-- Number watermark -->
          <span class="absolute -top-4 -right-4 text-9xl font-serif text-secondary opacity-50 group-hover:text-accent/20 transition-colors duration-300 select-none">
            {{ index + 1 }}
          </span>

          <component :is="step.icon" class="w-10 h-10 text-accent mb-6 relative z-10" />
          
          <h4 class="text-xl font-serif font-bold text-primary mb-3 relative z-10">{{ step.title }}</h4>
          <p class="text-gray-600 text-sm leading-relaxed relative z-10 group-hover:text-charcoal transition-colors">
            {{ step.description }}
          </p>

          <!-- Hover line -->
          <div class="absolute bottom-0 left-0 w-0 h-1 bg-accent group-hover:w-full transition-all duration-500"></div>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ClipboardList, Ruler, Scissors, UserCheck, Sparkles, Truck } from 'lucide-vue-next'

const steps = [
  {
    title: "Consultation Personnalisée",
    description: "Un échange privilégié pour définir votre style, vos besoins et vos envies pour cette pièce unique.",
    icon: ClipboardList
  },
  {
    title: "Sélection des Tissus",
    description: "Accès à notre collection exclusive de laines anglaises (Dormeuil, Scabal) et soies italiennes.",
    icon: Ruler
  },
  {
    title: "Prise de Mesures",
    description: "Plus de 30 points de mesure précis pour assurer un tombé parfait et une silhouette sublimée.",
    icon: Scissors
  },
  {
    title: "Patronage & Coupe",
    description: "Votre patron est dessiné à la main, puis le tissu est coupé avec une précision millimétrée.",
    icon: UserCheck
  },
  {
    title: "Essayages & Ajustements",
    description: "Des essayages intermédiaires pour affiner la coupe et assurer un confort absolu.",
    icon: Sparkles
  },
  {
    title: "Livraison & Finitions",
    description: "Derniers détails main, boutonnières, et livraison de votre costume prêt à porter.",
    icon: Truck
  }
]
</script>
