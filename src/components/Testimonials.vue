<template>
  <section id="temoignages" class="py-20 bg-secondary/30">
    <div class="container mx-auto px-6">
      <div class="text-center mb-16">
        <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">Ils nous font confiance</h3>
        <h2 class="text-4xl font-serif font-bold text-primary">Témoignages</h2>
      </div>

      <div class="max-w-4xl mx-auto relative">
        <!-- Carousel Content -->
        <div class="overflow-hidden">
          <div 
            class="flex transition-transform duration-500 ease-in-out" 
            :style="{ transform: `translateX(-${activeIndex * 100}%)` }"
          >
            <div 
              v-for="(testimonial, index) in testimonials" 
              :key="index"
              class="w-full flex-shrink-0 px-4"
            >
              <div class="bg-white p-12 shadow-sm text-center relative">
                <!-- Quote Icon -->
                <div class="text-6xl font-serif text-accent/20 absolute top-4 left-4">“</div>
                
                <p class="text-lg md:text-xl text-gray-600 font-light italic mb-8 relative z-10 leading-relaxed">
                  {{ testimonial.content }}
                </p>
                
                <div class="flex items-center justify-center space-x-4">
                  <div class="text-left">
                    <h4 class="font-serif font-bold text-primary">{{ testimonial.name }}</h4>
                    <span class="text-xs uppercase tracking-wider text-accent">{{ testimonial.role }}</span>
                  </div>
                </div>

                <!-- Stars -->
                <div class="flex justify-center space-x-1 mt-6">
                   <Star v-for="n in 5" :key="n" class="w-4 h-4 text-accent fill-current" />
                </div>
              </div>
            </div>
          </div>
        </div>

        <!-- Dots -->
        <div class="flex justify-center space-x-2 mt-8">
          <button 
            v-for="(_, index) in testimonials" 
            :key="index"
            @click="activeIndex = index"
            class="w-3 h-3 rounded-full transition-all duration-300"
            :class="[activeIndex === index ? 'bg-primary scale-110' : 'bg-gray-300 hover:bg-gray-400']"
          ></button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue'
import { Star } from 'lucide-vue-next'

const activeIndex = ref(0)
const testimonials = [
  {
    name: "Jean-Philippe D.",
    role: "Chef d'Entreprise",
    content: "Un service exceptionnel. Le costume est d'une précision chirurgicale, et le tissu Dormeuil conseillé est parfait pour mes déplacements. Une vraie maison de tradition."
  },
  {
    name: "Thomas & Sarah",
    role: "Mariés 2024",
    content: "Pour mon mariage, je voulais quelque chose d'unique. L'équipe a su écouter mes envies et créer un smoking qui a fait l'unanimité. Merci pour votre patience et votre savoir-faire."
  },
  {
    name: "Marc L.",
    role: "Avocat",
    content: "Client depuis 10 ans, je n'ai jamais été déçu. La coupe est toujours impeccable et le service est digne des plus grandes maisons parisiennes."
  }
]

let intervalId: any

const startAutoPlay = () => {
  intervalId = setInterval(() => {
    activeIndex.value = (activeIndex.value + 1) % testimonials.length
  }, 5000)
}

onMounted(() => {
  startAutoPlay()
})

onUnmounted(() => {
  clearInterval(intervalId)
})
</script>
