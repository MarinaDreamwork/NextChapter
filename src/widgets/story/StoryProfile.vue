<script setup lang="ts">
import luchikImage from '@/assets/images/luchik/1.jpg';
</script>

<template>
  <main class="bg-[var(--background)] min-h-0 h-full flex flex-col">
    <div class="mx-auto max-w-3xl px-6 py-14">
      <h1 class="text-5xl font-semibold text-amber-700 text-center fade-in">Лучик</h1>

      <p class="mt-6 text-lg text-[var(--muted)] text-center fade-in">
        История одной маленькой жизни в огромном мире.
      </p>

      <div class="p-5 min-h-0 flex-1">
        <img
          :src="luchikImage"
          class="h-[calc(100vh-15rem)] w-full rounded-3xl object-cover rounded-3xl object-cover opacity-0 fade-in shadow-[0_0_40px_rgba(46,42,39,0.12)]"
          alt="Лучик"
        />
      </div>
    </div>
  </main>
</template>
