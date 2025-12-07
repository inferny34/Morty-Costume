<template>
  <footer class="bg-primary text-white py-16 border-t border-white/10">
    <div class="container mx-auto px-6">
      <div class="grid grid-cols-1 md:grid-cols-4 gap-12 mb-12">
        
        <!-- Brand -->
        <div class="col-span-1 md:col-span-1">
          <h2 class="text-2xl font-serif font-bold mb-6">MORTY COSTUME</h2>
          <p class="text-white/60 text-sm leading-relaxed mb-6">
            L'excellence du sur-mesure masculin à Paris. 
            Tradition, précision et élégance depuis 1987.
          </p>
          <div class="flex space-x-4">
            <a href="#" class="text-white/60 hover:text-accent transition-colors"><Instagram class="w-5 h-5" /></a>
            <a href="#" class="text-white/60 hover:text-accent transition-colors"><Facebook class="w-5 h-5" /></a>
            <a href="#" class="text-white/60 hover:text-accent transition-colors"><Linkedin class="w-5 h-5" /></a>
          </div>
        </div>

        <!-- Links -->
        <div>
          <h4 class="text-sm uppercase tracking-widest font-bold mb-6 text-accent">La Maison</h4>
          <ul class="space-y-3 text-sm text-white/60">
            <li><a href="#maison" class="hover:text-white transition-colors">Notre Histoire</a></li>
            <li><a href="#savoir-faire" class="hover:text-white transition-colors">Savoir-Faire</a></li>
            <li><a href="#temoignages" class="hover:text-white transition-colors">Témoignages</a></li>
            <li><a href="#" class="hover:text-white transition-colors">Recrutement</a></li>
          </ul>
        </div>

        <!-- Collections -->
        <div>
          <h4 class="text-sm uppercase tracking-widest font-bold mb-6 text-accent">Collections</h4>
          <ul class="space-y-3 text-sm text-white/60">
            <li><a href="#collections" class="hover:text-white transition-colors">Costumes Business</a></li>
            <li><a href="#collections" class="hover:text-white transition-colors">Cérémonie & Mariage</a></li>
            <li><a href="#sur-mesure" class="hover:text-white transition-colors">Chemises Sur-Mesure</a></li>
            <li><a href="#matieres" class="hover:text-white transition-colors">Nos Tissus</a></li>
          </ul>
        </div>

        <!-- Newsletter -->
        <div>
          <h4 class="text-sm uppercase tracking-widest font-bold mb-6 text-accent">Newsletter</h4>
          <p class="text-white/60 text-sm mb-4">Recevez nos invitations privées.</p>
          <form class="flex border-b border-white/20 pb-2">
            <input 
              type="email" 
              placeholder="Votre email" 
              class="bg-transparent w-full outline-none text-sm placeholder-white/40 focus:placeholder-white/60"
            />
            <button type="submit" class="text-accent uppercase text-xs font-bold tracking-widest hover:text-white transition-colors">
              OK
            </button>
          </form>
        </div>
      </div>

      <div class="border-t border-white/10 pt-8 flex flex-col md:flex-row justify-between items-center text-xs text-white/40">
        <p>&copy; {{ new Date().getFullYear() }} Morty Costume. Tous droits réservés.</p>
        <div class="flex space-x-6 mt-4 md:mt-0">
          <a href="#" class="hover:text-white transition-colors">Mentions Légales</a>
          <a href="#" class="hover:text-white transition-colors">Politique de Confidentialité</a>
          <a href="#" class="hover:text-white transition-colors">CGV</a>
        </div>
        <p class="mt-4 md:mt-0 italic">Fait main à Paris avec passion</p>
      </div>
    </div>
  </footer>
</template>

<script setup lang="ts">
import { Instagram, Facebook, Linkedin } from 'lucide-vue-next'
</script>
