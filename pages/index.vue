<script setup>
useHead({ title: 'Home' })
</script>

<template>
  <section class="text-center py-16">
    <h1 class="text-4xl font-bold text-gray-800 mb-4">Bienvenue sur FakeStore</h1>
    <p class="text-gray-600 mb-8">Découvrez notre catalogue de produits.</p>
    <NuxtLink
      to="/products"
      class="bg-indigo-600 text-white px-6 py-3 rounded-lg hover:bg-indigo-700"
    >
      Voir les produits
    </NuxtLink>
  </section>
</template>
