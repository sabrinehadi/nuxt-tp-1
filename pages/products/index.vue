<script setup>
definePageMeta({ layout: 'product' })
useHead({ title: 'Products' })

const { data: products, pending, error } = await useFetch('https://fakestoreapi.com/products')
</script>

<template>
  <section>
    <h1 class="text-3xl font-bold text-gray-800 mb-6">Nos produits</h1>
    <p v-if="pending">Chargement...</p>
    <p v-else-if="error" class="text-red-600">Erreur de chargement des produits.</p>
    <div v-else class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
      <ProductCard v-for="p in products" :key="p.id" :product="p" />
    </div>
  </section>
</template>
