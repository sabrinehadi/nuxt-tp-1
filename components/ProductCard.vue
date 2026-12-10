<script setup>
defineProps({
  product: { type: Object, required: true }
})
</script>

<template>
  <div class="bg-white rounded-xl shadow hover:shadow-lg transition flex flex-col p-4">
    <img :src="product.image" :alt="product.title" class="h-48 object-contain mb-4" />
    <h2 class="font-semibold text-gray-800 line-clamp-2 mb-2">{{ product.title }}</h2>
    <p class="text-sm text-gray-500 capitalize mb-2">{{ product.category }}</p>
    <p class="text-lg font-bold text-indigo-600 mb-4">${{ product.price }}</p>
    <NuxtLink
      :to="`/products/${product.id}`"
      class="mt-auto text-center bg-indigo-600 text-white py-2 rounded-lg hover:bg-indigo-700"
    >
      View details
    </NuxtLink>
  </div>
</template>
