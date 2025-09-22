<template>
  <svg
    :width="width"
    :height="height"
    viewBox="0 0 80 46"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
  >
    <circle cx="65" cy="31" r="15" fill="#99E7EB" />
    <circle cx="65" cy="31" r="11.25" fill="#FDE6F3" />
    <circle cx="20" cy="20" r="20" fill="#99E7EB" />
    <circle cx="20" cy="20" r="15" fill="#FDE6F3" />
  </svg>
</template>
<script setup>
import { defineProps } from 'vue'

defineProps({
  width: {
    type: Number,
    default: 80,
  },
  height: {
    type: Number,
    default: 48,
  },
})
</script>