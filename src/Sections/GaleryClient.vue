<template>
  <section class="pb-10">
    <header class="space-y-2 text-center py-4">
      <h2 class="text-primary font-medium text-2xl">Galería de clientes</h2>
      <div class="flex gap-2 justify-center">
        <Sparkles class="text-accent-teal" />
        <p class="text-text-body-dark">
          Algunos de los peluditos felices que han pasado por Pet's Lore
        </p>
      </div>
    </header>
    <div class="embla relative overflow-hidden">
      <div class="embla__viewport" ref="viewport">
  
        <div class="embla__container flex">
          <div
            class="embla__slide px-2 flex-[0_0_100%] sm:flex-[0_0_50%] lg:flex-[0_0_25%]"
            v-for="(slide, index) in slides"
            :key="index"
          >
            <img :src="slide" alt="Slide" class="w-full h-72 object-cover rounded-xl shadow-md" />
          </div>
        </div>
      </div>
      
      <button
        @click="scrollPrev"
        class="absolute top-1/2 -translate-y-1/2 left-2 bg-primary hover:bg-primary/90 text-white text-2xl rounded-full p-2 shadow cursor-pointer"
      >
        <ArrowLeft class="w-6 h-6" />
      </button>


      <button
        @click="scrollNext"
        class="absolute top-1/2 -translate-y-1/2 right-2 bg-primary hover:bg-primary/90 text-white text-2xl rounded-full p-2 shadow cursor-pointer"
      >
        <ArrowRight class="w-6 h-6" />
      </button>
    </div>
  </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import EmblaCarousel from 'embla-carousel'
import { ArrowLeft, ArrowRight, Sparkles } from 'lucide-vue-next'

const slides = [
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758501811/perro5_xbu9sr.jpg',
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758501811/perro4_gtyx53.jpg',
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758501811/perro2_m1xfoo.jpg',
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758502099/DogTwo_oq65dr.webp',
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758501811/perro3_ve3nmx.jpg',
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758501811/perro1_qv2gfn.jpg',
  'https://res.cloudinary.com/dxufh0gwx/image/upload/v1758502096/DogOne_sfb1u8.webp',
]

const viewport = ref(null)
let embla = null
let autoplayInterval = null

const scrollPrev = () => {
  if (embla) embla.scrollPrev()
}

const scrollNext = () => {
  if (embla) embla.scrollNext()
}

onMounted(() => {
  embla = EmblaCarousel(viewport.value, {
    loop: true,
    align: 'start',
    slidesToScroll: 1,
  })

  // Auto play
  autoplayInterval = setInterval(() => {
    if (embla) embla.scrollNext()
  }, 3000)
})

onUnmounted(() => {
  if (autoplayInterval) clearInterval(autoplayInterval)
})
</script>

<style scoped>
.embla__container {
  display: flex;
}
</style>
