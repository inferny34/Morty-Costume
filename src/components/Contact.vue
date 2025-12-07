<template>
  <section id="contact" class="py-20 bg-white">
    <div class="container mx-auto px-6">
      <div class="flex flex-col md:flex-row shadow-2xl rounded-sm overflow-hidden">
        
        <!-- Map / Image Area -->
        <div class="w-full md:w-1/2 relative bg-gray-100 min-h-[400px]">
          <img 
            src="https://images.unsplash.com/photo-1549637642-90187f64f420?ixlib=rb-1.2.1&auto=format&fit=crop&w=1000&q=80" 
            alt="Paris Boutique" 
            class="w-full h-full object-cover opacity-80"
          />
          <div class="absolute inset-0 bg-primary/40 flex items-center justify-center">
             <div class="text-center text-white p-8 border border-white/30 bg-primary/30 backdrop-blur-sm m-10">
               <h3 class="font-serif text-2xl mb-4">L'Atelier Parisien</h3>
               <p class="font-light">15 rue de la Paix<br>75002 Paris</p>
             </div>
          </div>
        </div>

        <!-- Contact Info -->
        <div class="w-full md:w-1/2 p-12 bg-white flex flex-col justify-center">
          <h3 class="text-accent uppercase tracking-widest text-sm font-bold mb-4">Nous Contacter</h3>
          <h2 class="text-3xl font-serif font-bold text-primary mb-8">Rendez-vous & Informations</h2>
          
          <div class="space-y-6 text-gray-600">
            <div class="flex items-start space-x-4">
              <MapPin class="w-5 h-5 text-accent mt-1" />
              <div>
                <span class="block font-bold text-primary">Adresse</span>
                <span>15 rue de la Paix, 75002 Paris</span>
              </div>
            </div>

            <div class="flex items-start space-x-4">
              <Phone class="w-5 h-5 text-accent mt-1" />
              <div>
                <span class="block font-bold text-primary">Téléphone</span>
                <a href="tel:+33142600000" class="hover:text-accent transition-colors">+33 1 42 60 00 00</a>
              </div>
            </div>

            <div class="flex items-start space-x-4">
              <Mail class="w-5 h-5 text-accent mt-1" />
              <div>
                <span class="block font-bold text-primary">Email</span>
                <a href="mailto:contact@morty-costume.fr" class="hover:text-accent transition-colors">contact@morty-costume.fr</a>
              </div>
            </div>

            <div class="flex items-start space-x-4">
              <Clock class="w-5 h-5 text-accent mt-1" />
              <div>
                <span class="block font-bold text-primary">Horaires</span>
                <span>Lundi - Samedi : 10h - 19h<br>Sur rendez-vous uniquement</span>
              </div>
            </div>
          </div>

          <div class="mt-10">
            <a href="mailto:contact@morty-costume.fr" class="bg-primary text-white px-8 py-3 uppercase tracking-widest text-sm hover:bg-opacity-90 transition-all duration-300">
              Nous écrire
            </a>
          </div>
        </div>

      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { MapPin, Phone, Mail, Clock } from 'lucide-vue-next'
</script>
