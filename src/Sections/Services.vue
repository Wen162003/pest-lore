<template>
  <div
    id="Services"
    class="flex flex-col lg:flex-row items-stretch justify-between px-4 md:px-20 py-10 lg:gap-16 gap-4"
  >
    <!-- Texto + Cards -->
    <section class="space-y-7 w-full lg:w-1/2 flex flex-col">
      <div class="space-y-2 text-center">
        <h1 class="font-semibold text-2xl md:text-4xl text-text-heading">
          Servicios en Pet's Lore
        </h1>
        <p class="text-text-body-dark">
          Todos los baños incluyen: corte de uñas, limpieza de oídos, hidratación de pulpejitos,
          perfumado y un lindo accesorio decorativo.
        </p>
      </div>
      <div class="space-y-4 flex-1">
        <CardServicesComponent
          title="Baños Especializados"
          description="Baños con shampoos hipoalergénicos.
Baños medicados para pieles sensibles."
        />
        <CardServicesComponent
          title="Peluquería y Estilo"
          description="Corte de pelo personalizado para cada raza.
Queratina para perros de pelo largo (alisado y cepillado profesional).
Deslanado (eliminación de pelo muerto y control de muda)."
        />
        <CardServicesComponent
          title="Accesorios y Más"
          description="Placas de identificación personalizadas.
Juguetes para todos los tamaños de perro.
Detalles para que cada mascota luzca única."
        />
        <ButtonComponent @click="sendMessage" />
      </div>
    </section>

    <section
      class="w-full lg:w-1/2 flex flex-col text-center space-y-8 justify-center items-center"
    >
      <p class="text-text-body-dark">
        En Pet's Lore trabajamos con cita previa. Comunícate con nosotros para tener el
        gusto de darle a tu bebé un gran baño y atenderlo con todo el cariño que merece.
      </p>
      <div class="w-full h-full  overflow-hidden">
        <div v-if="!isLoaded" class="rounded-2xl w-full h-100  border-primary border-5 object-cover bg-bg-light-pink animate-pulse">
        </div>
        <img
          v-else
          class="rounded-2xl w-full h-100  border-primary border-5 object-cover"
          src="https://res.cloudinary.com/dxufh0gwx/image/upload/v1758570474/services_wawrp6.webp"
          alt="Perro en la peluqueria"
        />
      </div>
    </section>
  </div>
</template>

<script setup>
import { onMounted, ref } from 'vue'
import CardServicesComponent from '@/components/atoms/CardServicesComponent.vue'
import ButtonComponent from '../components/atoms/ButtonComponent.vue'

const mensaje = "☆ ✿ Hola Pet's Lore, me gustaría agendar una cita para mi mascotica ☆ ✿"
const link = ref(`https://wa.me/573142009597?text=${encodeURIComponent(mensaje)}`)

const isLoaded = ref(false)

const sendMessage = () => {
  window.open(link.value, '_blank')
}

onMounted(() => {
  const img = new Image()
  img.src = "https://res.cloudinary.com/dxufh0gwx/image/upload/v1758570474/services_wawrp6.webp"
  img.onload = () => {
    isLoaded.value = true
  }
})
</script>
