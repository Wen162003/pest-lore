<template>
  <svg
    :width="width"
    :height="height"
    viewBox="0 0 60 60"
    fill="none"
    xmlns="http://www.w3.org/2000/svg"
  >
    <circle cx="30" cy="30" r="29.5" stroke="#EC008B" />
    <path
      d="M22.8 26.4C24.7882 26.4 26.4 24.7882 26.4 22.8C26.4 20.8117 24.7882 19.2 22.8 19.2C20.8117 19.2 19.2 20.8117 19.2 22.8C19.2 24.7882 20.8117 26.4 22.8 26.4Z"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M25.344 25.344L30 30"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M39.6 20.4L25.344 34.656"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M22.8 40.8C24.7882 40.8 26.4 39.1882 26.4 37.2C26.4 35.2118 24.7882 33.6 22.8 33.6C20.8117 33.6 19.2 35.2118 19.2 37.2C19.2 39.1882 20.8117 40.8 22.8 40.8Z"
      stroke="#EC008B"
      stroke-width="2"
      stroke-linecap="round"
      stroke-linejoin="round"
    />
    <path
      d="M33.36 33.36L39.6 39.6"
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