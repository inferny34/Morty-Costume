<template>
  <section id="sur-mesure" class="py-20 md:py-32 bg-primary text-white relative overflow-hidden">
    <!-- Background Decor -->
    <div class="absolute top-0 right-0 w-1/3 h-full bg-white/5 skew-x-12 transform translate-x-20"></div>

    <div class="container mx-auto px-6 relative z-10">
      <div class="flex flex-col md:flex-row gap-16">
        
        <!-- Info Column -->
        <div class="w-full md:w-1/2">
          <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">L'Expérience</h3>
          <h2 class="text-4xl md:text-5xl font-serif font-bold mb-8">Votre Costume Unique</h2>
          
          <div class="space-y-8 mb-12">
            <div class="flex items-start space-x-6">
              <div class="bg-accent/20 p-3 rounded-full">
                <Clock class="w-6 h-6 text-accent" />
              </div>
              <div>
                <h4 class="text-xl font-serif mb-2">Délais de Création</h4>
                <p class="text-white/70 text-sm">Prévoyez 6 à 8 semaines pour la réalisation complète de votre costume, incluant 3 essayages.</p>
              </div>
            </div>

            <div class="flex items-start space-x-6">
              <div class="bg-accent/20 p-3 rounded-full">
                <CreditCard class="w-6 h-6 text-accent" />
              </div>
              <div>
                <h4 class="text-xl font-serif mb-2">Investissement</h4>
                <p class="text-white/70 text-sm">
                  Costume deux pièces à partir de 1 800€ <br>
                  Costume trois pièces à partir de 2 400€
                </p>
              </div>
            </div>
          </div>
          
          <div class="p-6 border border-white/20 bg-white/5 backdrop-blur-sm rounded-sm">
            <p class="italic text-white/90">
              "L'élégance n'est pas une question de luxe, c'est une question d'attitude."
            </p>
          </div>
        </div>

        <!-- Booking Form -->
        <div class="w-full md:w-1/2">
          <form class="bg-white p-8 md:p-10 shadow-2xl rounded-sm text-charcoal" @submit.prevent="submitForm">
            <h3 class="text-2xl font-serif font-bold text-primary mb-6">Demande de Rendez-vous</h3>
            
            <div class="space-y-6">
              <div class="grid grid-cols-2 gap-6">
                <div>
                  <label class="block text-xs uppercase tracking-wider text-gray-500 mb-2">Prénom</label>
                  <input type="text" class="w-full border-b border-gray-300 py-2 focus:border-accent focus:outline-none transition-colors" required />
                </div>
                <div>
                  <label class="block text-xs uppercase tracking-wider text-gray-500 mb-2">Nom</label>
                  <input type="text" class="w-full border-b border-gray-300 py-2 focus:border-accent focus:outline-none transition-colors" required />
                </div>
              </div>

              <div>
                <label class="block text-xs uppercase tracking-wider text-gray-500 mb-2">Email</label>
                <input type="email" class="w-full border-b border-gray-300 py-2 focus:border-accent focus:outline-none transition-colors" required />
              </div>

              <div>
                <label class="block text-xs uppercase tracking-wider text-gray-500 mb-2">Type de projet</label>
                <select class="w-full border-b border-gray-300 py-2 focus:border-accent focus:outline-none bg-transparent" required>
                  <option>Costume Business</option>
                  <option>Mariage / Cérémonie</option>
                  <option>Manteau</option>
                  <option>Autre</option>
                </select>
              </div>

              <div>
                <label class="block text-xs uppercase tracking-wider text-gray-500 mb-2">Message (Optionnel)</label>
                <textarea rows="3" class="w-full border-b border-gray-300 py-2 focus:border-accent focus:outline-none transition-colors resize-none"></textarea>
              </div>

              <button type="submit" class="w-full bg-primary text-white py-4 uppercase tracking-widest text-sm hover:bg-opacity-90 transition-colors duration-300">
                Confirmer la demande
              </button>
            </div>
          </form>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { Clock, CreditCard } from 'lucide-vue-next'

const submitForm = () => {
  // Placeholder for form submission logic
  console.log('Form submitted')
  alert('Votre demande de rendez-vous a bien été reçue. Nous vous contacterons sous 24h.')
}
</script>
