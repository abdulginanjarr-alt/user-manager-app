<template>
  <div class="min-h-screen flex flex-col bg-gray-50">
    <header class="bg-blue-700 text-white px-6 py-4 shadow-md flex items-center justify-between">
      <div class="flex items-center gap-3">
        <span class="text-2xl">👥</span>
        <h1 class="text-xl font-bold">User Manager</h1>
      </div>
      <div class="flex gap-3">
        <RouterLink to="/" class="text-sm hover:text-blue-200 transition-colors">Daftar User</RouterLink>
        <RouterLink to="/add" class="text-sm bg-white text-blue-700 px-3 py-1 rounded-lg font-semibold hover:bg-blue-50 transition-colors">+ Tambah User</RouterLink>
      </div>
    </header>
    <main class="flex-1 p-6">
      <slot />
    </main>
  </div>
</template>

<script setup>
import { RouterLink } from 'vue-router'
</script>
