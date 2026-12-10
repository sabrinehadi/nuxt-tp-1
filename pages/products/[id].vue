<script setup>
definePageMeta({ layout: 'product' })

const route = useRoute()

const { data: product, pending, error } = useFetch(
  () => `https://fakestoreapi.com/products/${route.params.id}`,
  { key: () => `product-${route.params.id}`, server: false }
)

useHead({ title: () => product.value?.title || 'Product' })
</script>

<template>
  <section>
    <p v-if="pending">Chargement...</p>
    <p v-else-if="error" class="text-red-600">Erreur : {{ error.message }}</p>
    <p v-else-if="!product" class="text-red-600">Produit introuvable.</p>
    <ProductDetails v-else :product="product" />
  </section>
</template>
