<script setup>

import Card from "@/Components/Card.vue";

const items = [
  {
    id: 1,
    name: "Стул 1",
    image: 'src/components/images/stul1.png',
    price: 1000
  },
  {
    id: 2,
    name: "Стул 2",
    image: 'src/components/images/stul2.png',
    price: 1001,
    oldPrice: 10001,
  },
  {
    id: 3,
    name: "Стул 3",
    image: 'src/components/images/stul3.png',
    price: 1002
  },
  {
    id: 4,
    name: "Стул 4",
    image: 'src/components/images/stul4.png',
    price: 1003,
    oldPrice: 10003,
  },
  {
    id: 5,
    name: "Стул 5",
    image: 'src/components/images/stul5.png',
    price: 1004
  },
  {
    id: 6,
    name: "Стул 6",
    image: 'src/components/images/stul6.png',
    price: 1005,
    oldPrice: 10005,
  },
  {
    id: 7,
    name: "Стул 7",
    image: 'src/components/images/stul7.png',
    price: 1006
  },
  {
    id: 8,
    name: "Стул 8",
    image: 'src/components/images/stul8.png',
    price: 1007
  },
]

</script>

<template>
  <section class="px-10 py-8 max-w-[1200px] m-auto">

    <div class="flex items-center gap-3 mb-2">
      <div class="w-8 h-px bg-gray-400"></div>
      <span class="text-xs text-yellow-600 uppercase">Каталог</span>
    </div>

    <div class="flex items-center justify-between mb-8 ">
      <h2 class="text-4xl font-semibold text-gray-900">Лучшие новинки</h2>
      <div class="flex gap-2">
        <button class="px-4 py-2 bg-gray-900 text-white text-sm rounded">Мебель</button>
        <button class="px-4 py-2 text-gray-600 text-sm">Свет</button>
        <button class="px-4 py-2 text-gray-600 text-sm">Декор</button>
      </div>
    </div>

    <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-4 sm:grid gap-5 place-items-center">
      <Card v-for="item in items" :key="item.id" :product="item"/>
    </div>

  </section>
</template>

<style scoped></style>
