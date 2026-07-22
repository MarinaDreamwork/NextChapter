<script setup lang="ts">
import type { StoryPost } from '@entities/types';

defineProps<{
  post: StoryPost;
}>();
</script>

<template>
  <article>
    <time class="text-sm font-medium text-[#C97A63]"> {{ post.date }}</time>

    <h3 class="mt-2 text-lg font-medium text-[#3D332E]">{{ post.title }}</h3>

    <p class="mt-3 leading-relaxed text-[#5F514A]">
      {{ post.text }}
    </p>
    <img class="mx-auto h-60 flex-1 rounded-2xl object-cover" :src="post.image" alt="kitten" />
  </article>
</template>
