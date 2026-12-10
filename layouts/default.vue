<template>
  <div class="min-h-screen flex flex-col bg-gray-50">
    <header class="bg-indigo-600 text-white">
      <nav class="max-w-6xl mx-auto flex items-center justify-between p-4">
        <NuxtLink to="/" class="text-xl font-bold">FakeStore</NuxtLink>
        <div class="flex gap-6">
          <NuxtLink to="/" class="hover:underline">Home</NuxtLink>
          <NuxtLink to="/products" class="hover:underline">Products</NuxtLink>
          <NuxtLink to="/about" class="hover:underline">About</NuxtLink>
        </div>
      </nav>
    </header>
    <main class="flex-1 max-w-6xl mx-auto w-full p-6">
      <slot />
    </main>
    <footer class="bg-gray-800 text-gray-300 text-center p-4">
      ENSAS - GIIA | Nuxt 3 TP 1
    </footer>
  </div>
</template>
