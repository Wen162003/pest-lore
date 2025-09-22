<template>
  <section id="AboutMe" class="">
    <img src="../assets/img/cloud.webp" alt="nubes arriba" class="w-full z-10 relative">
    <div class=" bg-bg-light-pink lg:gap-19 flex flex-col-reverse gap-4 py-4 lg:flex-row  px-2 lg:px-20 z-20 relative">
      <section>
        <img src="../assets/img/Person.webp" alt="fondo nube" class="object-cover size-full lg:size-[500px]" />
      </section>
      <section class="w-full lg:w-1/2 space-y-4 lg:py-10">
        <h1 class="font-semibold text-text-heading text-2xl lg:text-4xl text-center">
          Cómo nació <strong class="text-primary">Pet's Lore</strong>
        </h1>
        <div class="space-y-5">
          <div class="flex gap-4">
             <Heart :height="60" :width="125" />
            <p class="text-text-body-dark">
              Desde muy joven, Yesica Lorena descubrió su amor por el cuidado y la estética de los
              perros. Lo que comenzó como una pasión, pronto se convirtió en una vocación.
            </p>
          </div>
          <div class="flex gap-4">
      
            <Scissors :height="60" :width="120" />
            <p class="text-text-body-dark">
              Con <strong class="text-text-heading">más de 12 años de experiencia</strong> en
              estética canina, decidió especializarse para ofrecer un servicio profesional,
              responsable y lleno de cariño.
            </p>
          </div>
          <div class="flex gap-4">
            <Rocket :height="60" :width="230" />
            <p class="text-text-body-dark">
              En el 2021, decidió dar un gran paso y crear su propio negocio: Pets Lore, un espacio
              dedicado al bienestar y la belleza de las mascotas. Hoy, Pets Lore es más que una
              estética canina: es un lugar donde cada perrito recibe atención personalizada, cariño
              y el cuidado que merece.
            </p>
          </div>
        </div>
        <p class="text-text-body-dark text-center mt-11">
          La visión de Pet's Lore es seguir creciendo como un lugar de confianza donde cada mascota
          se sienta feliz, cuidada y especial.
        </p>
      </section>
    </div>
    <img src="../assets/img/cloud.webp" alt="nubes abajo" class="w-full rotate-180 z-10 relative">
  </section>
</template>

<script setup>
 import Heart from '@/components/icons/Heart.vue'
 import Rocket from '@/components/icons/Rocket.vue';
 import Scissors from '@/components/icons/Scissors.vue';

</script>
