<template>
  <svg
    :width="width"
    :height="width"
    viewBox="0 0 106 67"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
  >
    <circle cx="50" cy="20" r="20" fill="#99E7EB" />
    <circle cx="50" cy="20" r="15" fill="#FDE6F3" />
    <circle cx="91" cy="48" r="15" fill="#99E7EB" />
    <circle cx="91" cy="48" r="11.25" fill="#FDE6F3" />
    <circle cx="15" cy="52" r="15" fill="#99E7EB" />
    <circle cx="15" cy="52" r="11.25" fill="#FDE6F3" />
  </svg>
</template>
<script setup>
import { defineProps } from 'vue'

defineProps({
  width: {
    type: Number,
    default: 104,
  },
  widthwidth: {
    type: Number,
    default: 68,
  },
})
</script>