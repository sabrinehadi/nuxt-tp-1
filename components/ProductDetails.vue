<script setup>
defineProps({
  product: { type: Object, required: true }
})
</script>

<template>
  <div class="grid md:grid-cols-2 gap-8 bg-white rounded-xl shadow p-6">
    <img :src="product.image" :alt="product.title" class="w-full max-h-96 object-contain" />
    <div class="flex flex-col gap-4">
      <h1 class="text-2xl font-bold text-gray-800">{{ product.title }}</h1>
      <span class="text-sm text-gray-500 capitalize">{{ product.category }}</span>
      <p class="text-gray-600">{{ product.description }}</p>
      <p v-if="product.rating" class="text-yellow-600">
        ★ {{ product.rating.rate }} ({{ product.rating.count }} avis)
      </p>
      <p class="text-3xl font-bold text-emerald-600">${{ product.price }}</p>
      <NuxtLink to="/products" class="text-indigo-600 hover:underline">← Retour aux produits</NuxtLink>
    </div>
  </div>
</template>
