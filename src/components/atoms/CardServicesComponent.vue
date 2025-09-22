<template>
  <div
    class="flex items-start gap-3 p-4 rounded-lg border border-primary 
           transition-transform duration-300 ease-in-out 
           hover:scale-105 hover:shadow-xl"
  >
    <PawPrint class="w-8 h-8 flex-shrink-0 text-decor-pink fill-decor-pink" stroke="currentColor" />
    <div>
      <h3 class="font-semibold text-text-heading">
        {{ title }}
      </h3>
      <p class="text-text-body-dark">
        {{ description }}
      </p>
    </div>
  </div>
</template>

<script setup>
import { PawPrint } from 'lucide-vue-next'

defineProps({
  title: String,
  description: String,
})
</script>
