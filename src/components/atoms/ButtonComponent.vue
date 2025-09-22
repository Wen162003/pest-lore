<template>
  <button
    class="flex items-center cursor-pointer bg-primary text-text-on-primary gap-2 px-4 py-2 rounded-full font-medium shadow-md transition-transform hover:scale-105"
  >
    <span>Contáctanos</span>
    <MessageSquareHeart class="w-6 h-6" />
  </button>
</template>

<script setup>
import { MessageSquareHeart } from 'lucide-vue-next'
</script>
