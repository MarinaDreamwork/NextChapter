<script setup lang="ts">
import { ref } from 'vue';
import SimkaPhoto from '@/assets/images/others/1.jpg';
import BlackyPhoto from '@/assets/images/others/2.jpg';

const isExpanded = ref(false);
</script>

<template>
  <section class="rounded-3xl border border-[#E8C2B6] bg-[#FFFCF9] p-6">
    <h2 class="text-xl font-semibold text-[#3D332E]">🐾 До встречи с Лучиком</h2>

    <p class="mt-4 leading-relaxed text-[#5F514A]">
      У Лучика есть мама, с которой он сейчас выживает на улице. Я очень надеюсь, что однажды
      получится его поймать и приручить. Я так уже делала с котятами от этой кошки и надеюсь и
      сейчас получится. Но каждый день он взрослеет и надежда тает...
    </p>

    <button
      class="mt-5 rounded-full border border-[#C97A63] px-4 py-2 text-[#C97A63] transition hover:bg-[#C97A63] hover:text-white"
      @click="isExpanded = !isExpanded"
    >
      {{ isExpanded ? 'Скрыть' : 'Читать дальше' }}
    </button>

    <div v-if="isExpanded" class="mt-6">
      <p>Я связала для него лежанку...</p>

      <p class="mt-4">Но первыми ее протестировали мои домашние кошки 😸</p>
      <div class="flex gap-4 overflow-hidden">
        <img
          class="h-60 flex-1 rounded-2xl object-cover fade-in"
          :src="SimkaPhoto"
          alt="Симка в лежанке"
        />
        <img
          class="h-60 flex-1 rounded-2xl object-cover fade-in"
          :src="BlackyPhoto"
          alt="Чернуха в лежанке"
        />
      </div>
    </div>
  </section>
</template>
