
<script setup lang="ts">
const items = [
  '/carousel-1.jpg',
  '/carousel-2.jpg',
  '/carousel-3.jpg',
  '/carousel-4.jpg',
  '/carousel-5.jpg',
  '/carousel-6.jpg',
  '/carousel-7.jpg',
]
</script>

<template>
  <section class="carousel-section">
    <UCarousel
      v-slot="{ item }"
      loop
      arrows
      :autoplay="{ delay: 2000 }"
      wheel-gestures
      :prev="{ variant: 'solid' }"
      :next="{ variant: 'solid' }"
      :items="items"
      :ui="{
        item: 'basis-1/3 ps-0',
        prev: 'sm:start-8',
        next: 'sm:end-8',
        container: 'ms-0'
      }"
    >
      <img :src="item" width="320" height="320" class="carousel-img">
    </UCarousel>
  </section>
</template>

<style scoped>
.carousel-section {
  background: #f5f4fb;
  padding: 48px 0 56px;
  border-top: 1px solid rgba(139,92,246,.1);
  border-bottom: 1px solid rgba(139,92,246,.1);
}
.carousel-img {
  display: block;
  width: 100%;
  height: 320px;
  object-fit: cover;
}
</style>
