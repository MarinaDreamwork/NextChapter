<script setup lang="ts">
import posts from '@/assets/mock/diary.json';
import DiaryList from '@components/DiaryList.vue';
import StoryBackground from '@components/StoryBackground.vue';
import ContactCard from './ContactCard.vue';
</script>

<template>
  <aside
    class="h-full min-h-0 flex flex-col rounded-3xl border border-[#E8C2B6] bg-[var(--diary-background)] p-6 shadow-[0_0_40px_rgba(46,42,39,0.08)]"
  >
    <header class="mb-8">
      <h2 class="text-2xl font-semibold text-[#3D332E] text-center">📖 Дневник Лучика</h2>

      <p class="mt-2 text-sm text-[#8A7B72] text-center">
        История, которая пишется каждый день ...
      </p>
    </header>

    <StoryBackground />

    <div class="flex-1 overflow-y-auto">
      <DiaryList :posts="posts" />
    </div>

    <ContactCard />
  </aside>
</template>
