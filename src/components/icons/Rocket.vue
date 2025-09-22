<template>
  <svg :width="width" :height="height" viewBox="0 0 60 60" fill="none" xmlns="http://www.w3.org/2000/svg">
    <circle cx="30" cy="30" r="29.5" stroke="#EC008B" />
    <path
      d="M21 35.3999C19.2 36.9119 18.6 41.3999 18.6 41.3999C18.6 41.3999 23.088 40.7999 24.6 38.9999C25.452 37.9919 25.44 36.4439 24.492 35.5079C24.0255 35.0627 23.4111 34.8055 22.7666 34.7856C22.1222 34.7656 21.493 34.9844 21 35.3999Z"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M30 33.5999L26.4 29.9999C27.0385 28.3432 27.8426 26.7552 28.8 25.2599C30.1982 23.0243 32.1451 21.1836 34.4556 19.9128C36.766 18.6421 39.3632 17.9836 42 17.9999C42 21.2639 41.064 26.9999 34.8 31.1999C33.2842 32.1584 31.6762 32.9624 30 33.5999Z"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M26.4 30H20.4C20.4 30 21.06 26.364 22.8 25.2C24.744 23.904 28.8 25.2 28.8 25.2"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M30 33.6V39.6C30 39.6 33.636 38.94 34.8 37.2C36.096 35.256 34.8 31.2 34.8 31.2"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
  </svg>
</template>
<script setup>
import { defineProps } from 'vue'

defineProps({
  width: {
    type: Number,
    default: 60,
  },
  height: {
    type: Number,
    default: 60,
  },
})
</script>