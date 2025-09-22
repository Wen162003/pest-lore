<template>
  <div
    id="Contact"
    class="lg:px-20 w-full h-full relative flex flex-col items-center lg:text-start lg:flex-row lg:gap-60 py-10"
  >
    <section
      class="w-2/3 lg:w-56 space-y-2 flex flex-col items-center justify-center z-10 mb-4 lg:mb-0"
    >
      <div class="flex items-center gap-2">
        <img src="../assets/img/logopetslore.svg" alt="Logo Pet's Lore" class="w-15 h-15" />
        <span class="font-bold text-3xl text-gray-900">Pet's Lore</span>
      </div>
      <h2 class="text-text-body text-center lg:text-start">
        Peluqeria especializada para sus mascotas
      </h2>
    </section>

    <section class="flex flex-col gap-4 lg:flex-row justify-between flex-1 z-10">
      <section class="space-y-2">
        <h2 class="text-center text-xl text-text-subtitle font-medium">Contacto</h2>
        <ul class="space-y-2 text-text-body flex flex-col items-center">
          <li class="flex gap-2">
            <Instagram />
            <p>petslore2027</p>
          </li>
          <li class="flex gap-2">
            <Phone />
            <p>314 200 9597</p>
          </li>
        </ul>
      </section>

      <section class="space-y-2">
        <h2 class="text-center text-xl text-text-subtitle font-medium">Dirección</h2>
        <ul class="space-y-2 text-text-body flex flex-col items-center">
          <li class="flex gap-2">
            <MapPinHouse />
            <p>Cll 23 b sur #25-16</p>
          </li>
          <li class="flex gap-2">
            <MapPinHouse />
            <p>Barrio: canaima Neiva-huila</p>
          </li>
        </ul>
      </section>

      <section class="space-y-2">
        <h2 class="text-center space-y-2 text-xl text-text-subtitle font-medium">Información</h2>
        <ul class="space-y-2 text-text-body flex flex-col items-center">
          <li class="flex gap-2">
            <Clock />
            <p>Lunes a viernes de 8:00 am a 5:00 pm</p>
          </li>
          <li class="flex gap-2">
            <Clock />
            <p>Sabados de 8:00 am a 3:00 pm</p>
          </li>
        </ul>
      </section>

      <Mark class="hidden lg:block rotate-[33deg] absolute size-20 lg:size-auto left-76 top-5" />
      <Round
        :width="85"
        :height="64"
        class="-rotate-[35deg] absolute left-2 top-0 lg:left-6 lg:-top-1"
      />
      <RoundTwo :height="48" :width="64" class="hidden lg:block absolute left-1/3 top-0" />
      <RoundTwo :height="48" :width="64" class="hidden lg:block absolute right-1/4 bottom-0 " />
      <MarkTwo :width="96" class="hidden lg:block rotate-[60deg] absolute right-1/4 -top-15" />
      <MarkTwo class="hidden lg:block absolute right-0 bottom-0" />
      <!-- textura movil -->
      <MarkOne class="rotate-[30deg] absolute right-4 md:right-30 md:top-10 top-0 lg:hidden" />
      <MarkOne class="md:block rotate-[30deg] absolute left-8 top-35 lg:hidden" />
      <MarkOne class="md:block rotate-[30deg] absolute right-8 top-35 lg:hidden" />
      <MarkOne class="md:block rotate-[30deg] absolute right-10 bottom-25 lg:hidden" />
      <MarkOne class="md:block rotate-[30deg] absolute left-10 bottom-23 lg:hidden" />
      <RoundTwo class="rotate-[33deg] lg:hidden absolute right-5 md:right-30 top-60" />
      <RoundTwo class="rotate-[60deg] lg:hidden md:left-30 absolute left-5 top-60" />
    </section>
  </div>
</template>

<script setup>
// texturas
import Mark from '@/components/icons/Mark.vue'
import MarkTwo from '@/components/icons/MarkTwo.vue'
import RoundTwo from '@/components/icons/RoundTwo.vue'
import Round from '@/components/icons/Round.vue'

// componentes
import { Instagram, Phone, MapPinHouse, Home, Scissors, Heart, Clock } from 'lucide-vue-next'
import MarkOne from '@/components/icons/MarkOne.vue'
</script>