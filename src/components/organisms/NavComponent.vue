<template>
  <nav class="w-full border-b border-accent-purple bg-white sticky top-0 z-50">
    <div class="mx-auto px-4 flex justify-between items-center h-16">
      <!-- Logo -->
      <div class="flex items-center gap-2">
        <img src="../../assets/img/logopetslore.svg" alt="Logo Pet's Lore" class="w-10 h-10" />
        <span class="font-bold text-xl text-text-heading">Pet's Lore</span>
      </div>

      <!-- Menú normal solo en grande -->
      <ul class="hidden lg:flex gap-8 text-text-body">
        <li v-for="item in navItems" :key="item.id">
          <a
            :href="`#${item.id}`"
            class="hover:text-primary transition-colors duration-300"
            :class="[activeSection === item.id ? 'text-primary' : 'text-text-body']"
            :aria-current="activeSection === item.id ? 'page' : null"
          >
            {{ item.label }}
          </a>
        </li>
      </ul>

      <!-- Redes sólo en grande -->
      <div class="hidden lg:flex items-center gap-4 text-text-body">
        <a
          href="https://www.instagram.com/petslore2427?igsh=dHp0bWU4b2R2N2Zk"
          target="_blank"
          class="flex items-center gap-1 hover:text-primary"
        >
          <Instagram class="w-5 h-5" />
          <span>@petslore2027</span>
        </a>

        <a :href="link" target="_blank" class="flex items-center gap-1 hover:text-primary">
          <Phone class="w-5 h-5" />
          <span>314 200 9597</span>
        </a>
      </div>

      <!-- Botón hamburguesa visible hasta lg -->
      <button @click="toggleMenu" class="lg:hidden">
        <Menu class="w-6 h-6 text-gray-800" />
      </button>
    </div>

    <!-- Menú desplegable móvil/mediano -->
    <div v-if="isOpen" class="lg:hidden bg-white border-t border-gray-200 px-4 py-3 space-y-2">
      <a
        v-for="item in navItems"
        :key="item.id"
        :href="`#${item.id}`"
        class="block text-gray-700 hover:text-primary"
        @click="isOpen = false"
      >
        {{ item.label }}
      </a>

      <div class="pt-3 border-t border-gray-200 space-y-2">
        <a
          href="https://www.instagram.com/petslore2427?igsh=dHp0bWU4b2R2N2Zk"
          target="_blank"
          class="flex items-center gap-2 text-gray-700 hover:text-primary"
        >
          <Instagram class="w-5 h-5" />
          <span>@petslore2027</span>
        </a>

        <a
          :href="link"
          target="_blank"
          class="flex items-center gap-2 text-gray-700 hover:text-primary"
        >
          <Phone class="w-5 h-5" />
          <span>314 200 9597</span>
        </a>
      </div>
    </div>
  </nav>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'
import { Instagram, Phone, Menu } from 'lucide-vue-next'

const mensaje = "☆ ✿ Hola Pet's Lore, me gustaría agendar una cita para mi mascotica ☆ ✿"
const link = ref(`https://wa.me/573142009597?text=${encodeURIComponent(mensaje)}`)

const isOpen = ref(false)
const toggleMenu = () => (isOpen.value = !isOpen.value)

const navItems = [
  { id: 'Hero', label: 'Inicio' },
  { id: 'Services', label: 'Servicios' },
  { id: 'AboutMe', label: 'Sobre mi' },
  { id: 'Contact', label: 'Contacto' },
]

const activeSection = ref('inicio')

let observer

onMounted(() => {
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          activeSection.value = entry.target.id
        }
      })
    },
    { threshold: 0.5 }
  )

  navItems.forEach((item) => {
    const section = document.getElementById(item.id)
    if (section) observer.observe(section)
  })
})

onUnmounted(() => {
  if (observer) observer.disconnect()
})
</script>
