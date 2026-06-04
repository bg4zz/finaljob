<template>
  <div class="group relative w-[220px] bg-white rounded-2xl shadow-md">
    <div class="relative h-[220px] flex items-center justify-center overflow-hidden rounded-2xl">
      <img :src="product.image" :alt="product.name" class="w-[160px] h-[160px]"/>

      <div
        class="absolute bottom-0 left-0 right-0 h-[52px] bg-black flex items-center justify-center gap-6 translate-y-full group-hover:translate-y-0 transition-transform duration-300">
        <ArrowLeftRight :size="20" class="text-white/70"/>
        <Heart :size="20" class="text-white/70"/>
        <ShoppingCart :size="20" class="text-white/70"/>
      </div>
    </div>

    <div class="px-3 pt-3 pb-4">
      <div class="flex items-start justify-between gap-2">
        <span class="text-[15px] font-medium">{{ product.name }}</span>
        <div class="flex shrink-0">
          <Star v-for="i in 5" :key="i" :size="13" class="fill-yellow-400 text-yellow-400"/>
        </div>
      </div>

      <div class="flex items-baseline gap-2 mt-2">
        <span class="text-[17px] font-semibold">{{ product.price }} ₽</span>
        <span v-if="product.oldPrice"
              class="text-[13px] text-gray-400 line-through">{{ product.oldPrice }} ₽</span>
      </div>
    </div>
  </div>
</template>

<script setup>
import {ArrowLeftRight, Heart, ShoppingCart, Star} from 'lucide-vue-next'

defineProps({
  product: Object
})
</script>
