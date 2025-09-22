<template>
  <HeroLoader v-if="!isLoaded" />
  <div
    v-else
    id="Hero"
    class="flex flex-col lg:flex-row lg:justify-between px-6 md:px-20 py-10 gap-10 md:gap-4 relative items-center md:items-start"
  >
    <section class="space-y-4 md:w-lg sm:pt-14 text-left z-10">
      <h1 class="text-text-heading font-bold text-4xl md:text-5xl">PET'S LORE</h1>
      <h2 class="text-2xl md:text-3xl font-medium text-text-subtitle">
        Peluqueria especializada para <br />
        sus mascotas
      </h2>
      <p class="text-text-body">
        En nuestra estética canina consentimos a tu mejor amigo con baños relajantes, cortes de pelo
        profesionales y un cuidado lleno de cariño. Aquí los peluditos no solo se ven bien, ¡también
        se sienten felices!
      </p>
      <ButtonComponent @click="sendMessage" />
    </section>

    <section>
      <img src="https://res.cloudinary.com/dxufh0gwx/image/upload/v1758577139/PawHero_oi1fb8.webp" alt="huella" class="relative z-10" />

      <MarkTwo class="absolute hidden md:block right-0 md:left-0 top-1 lg:top-4" />
      <RoundTwo class="absolute hidden lg:block left-[30%] top-10" />
      <Mark class="rotate-[33deg] hidden lg:block absolute lg:left-3/7 top-10" />
      <RoundTwo class="rotate-[120deg] hidden lg:block absolute top-20 right-20" />
      <Mark class="rotate-[33deg] hidden lg:block absolute right-10 bottom-20" />
      <Round class="absolute bottom-7 md:bottom-20 md:right-20 lg:bottom-0 right-0 lg:right-130" />
      <Mark class="absolute hidden md:block lg:left-90 top-4/10 md:top-20 md:left-7/10 lg:top-[55%]" />
      <RoundTwo
        :width="70"
        class="rotate-[-50deg] lg:rotate-[50deg] absolute right-1 lg:left-2 bottom-95 lg:bottom-70"
      />
      <Mark
        class="rotate-[33deg] hidden md:block absolute left-0 lg:left-5 bottom-5 lg:bottom-20"
      />
      <Mark class="rotate-[33deg] left-0 absolute bottom-70 md:top-90 lg:hidden" />
      <MarkOne class="rotate-[60deg] absolute left-0 md:hidden top-165" />
      <MarkOne class="rotate-[60deg] absolute left-18 md:hidden top-165" />
      <MarkOne class="absolute right-0 md:hidden top-22" />
      <MarkOne class="absolute right-20 md:hidden top-98" />
    </section>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
// texturas
import Mark from '@/components/icons/Mark.vue'
import MarkTwo from '@/components/icons/MarkTwo.vue'
import RoundTwo from '@/components/icons/RoundTwo.vue'
import Round from '@/components/icons/Round.vue'
import MarkOne from '@/components/icons/MarkOne.vue'

// componentes
import ButtonComponent from '../components/atoms/ButtonComponent.vue'
import HeroLoader from './HeroLoader.vue'


const mensaje = "☆ ✿ Hola Pet's Lore, me gustaría agendar una cita para mi mascotica ☆ ✿"
const link = ref(`https://wa.me/573142009597?text=${encodeURIComponent(mensaje)}`)

const isLoaded = ref(false)

const sendMessage = () => {
  window.open(link.value, '_blank')
}

onMounted(() => {
  const img = new Image()
  img.src = "https://res.cloudinary.com/dxufh0gwx/image/upload/v1758577139/PawHero_oi1fb8.webp"
  img.onload = () => {
    isLoaded.value = true
  }
})
</script>
