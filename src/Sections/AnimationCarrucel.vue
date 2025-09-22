<script setup>
import { ShowerHead, Cat, Bubbles, Dog, Bone, PawPrint, Heart, Scissors } from 'lucide-vue-next'

const icons = [
  ShowerHead,
  Cat,
  Bubbles,
  Bone,
  Cat,
  PawPrint,
  Heart,
  Dog,
  Scissors,
  Bone,
  Bubbles,
  ShowerHead,
  Dog
]
</script>

<template>
  <div class="slider border-t border-b border-accent-purple text-accent-purple py-4 overflow-hidden">
    <div class="slide-track">
      <!-- duplicamos el array para que se vea continuo -->
      <div v-for="(Icon, i) in icons.concat(icons)" :key="i" class="slide">
        <component :is="Icon" :size="50" :stroke-width="1" />
      </div>
    </div>
  </div>
</template>

<style scoped>
.slider {
  position: relative;
  width: 100%;
  display: flex;
  align-items: center;
}

.slider .slide-track {
  display: flex;
  gap: 100px;
  animation: scroll 20s linear infinite;
}

.slider .slide {
  flex-shrink: 0;
  display: flex;
  align-items: center;
  justify-content: center;
}

@keyframes scroll {
  0% {
    transform: translateX(0);
  }
  100% {
    /* Ajusta el desplazamiento según cantidad y gap */
    transform: translateX(calc(-150px * 13));
  }
}
</style>
