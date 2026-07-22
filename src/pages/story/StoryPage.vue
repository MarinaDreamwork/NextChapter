<script setup lang="ts">
import StoryDiary from '@/widgets/story/StoryDiary.vue';
import StoryProfile from '@/widgets/story/StoryProfile.vue';
</script>

<template>
  <div
    class="h-dvh items-stretch min-h-0 overflow-hidden grid gap-8 px-5 py-6 lg:grid-cols-[1.2fr_0.8fr]"
  >
    <StoryProfile />
    <StoryDiary />
  </div>
</template>
