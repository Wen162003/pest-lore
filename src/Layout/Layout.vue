<template>
  <div>
    <NavComponent />
    <router-view />
    <FooterComponent />
  </div>
</template>

<script setup>
import NavComponent from '@/components/organisms/NavComponent.vue'
import FooterComponent from '@/components/organisms/FooterComponent.vue'
</script>