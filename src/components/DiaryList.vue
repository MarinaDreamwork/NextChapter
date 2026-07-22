<script setup lang="ts">
import type { StoryPost } from '@/entities/types';
import DiaryItem from './DiaryItem.vue';

defineProps<{
  posts: Array<StoryPost>;
}>();
</script>

<template>
  <div v-for="post in posts" :key="post.id" class="mt-6">
    <DiaryItem :post="post" />
  </div>
</template>
