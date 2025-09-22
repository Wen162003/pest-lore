<script setup>
import Mark from '@/components/icons/Mark.vue';
import MarkOne from '@/components/icons/MarkOne.vue';
import Round from '@/components/icons/Round.vue';
import RoundTwo from '@/components/icons/RoundTwo.vue';

</script>

<template>
  <!-- Skeleton Loader para el Hero -->
  <div
    id="HeroLoader"
    class="flex w-full flex-col lg:flex-row lg:justify-between px-6 md:px-20 py-10 gap-10 md:gap-4 relative items-center md:items-start animate-pulse"
  >
    <!-- Sección Izquierda -->
    <section class="space-y-4 md:w-2xl sm:pt-14 text-left z-10 w-full">
      <!-- Título skeleton -->
      <div class="h-10 w-2/3 bg-bg-light-pink rounded"></div>

      <!-- Subtítulo skeleton -->
      <div class="h-6 w-1/2 bg-bg-light-pink rounded"></div>
      <div class="h-6 w-2/3 bg-bg-light-pink rounded"></div>

      <!-- Texto skeleton -->
      <div class="h-4 w-full bg-bg-light-pink rounded"></div>
      <div class="h-4 w-5/6 bg-bg-light-pink rounded"></div>
      <div class="h-4 w-4/6 bg-bg-light-pink rounded"></div>

      <!-- Botón skeleton -->
      <div class="h-10 w-32 bg-bg-light-pink rounded"></div>
    </section>

    <!-- Sección Imagen -->
    <section class="w-full flex justify-end">
      <!-- Imagen skeleton -->
      <div class="h-96 w-2/3 bg-bg-light-pink rounded-lg"></div>
    </section>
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
  </div>
</template>