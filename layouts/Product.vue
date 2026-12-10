<template>
  <div class="min-h-screen flex flex-col bg-white">
    <header class="bg-emerald-600 text-white">
      <nav class="max-w-6xl mx-auto flex items-center justify-between p-4">
        <NuxtLink to="/products" class="text-xl font-bold">Store</NuxtLink>
        <div class="flex gap-6">
          <NuxtLink to="/" class="hover:underline">Home</NuxtLink>
          <NuxtLink to="/products" class="hover:underline">All products</NuxtLink>
        </div>
      </nav>
    </header>
    <main class="flex-1 max-w-6xl mx-auto w-full p-6">
      <slot />
    </main>
    <footer class="bg-gray-900 text-gray-300 text-center p-4">
      FakeStore API
    </footer>
  </div>
</template>
