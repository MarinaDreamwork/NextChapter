<template>
  <section
    class="flex min-h-screen items-center justify-center px-6"
    style="background: var(--background)"
  >
    <div class="mx-auto max-w-4xl text-center">
      <span
        class="mb-8 inline-block rounded-full border border-stone-200 bg-white px-4 py-2 text-sm text-stone-600 shadow-sm"
      >
        🐈 Первая история проекта
      </span>

      <h1 class="text-5xl font-light tracking-tight text-stone-900 md:text-7xl">NextChapter</h1>

      <p class="mx-auto mt-8 max-w-2xl text-2xl leading-relaxed text-stone-700">
        История маленькой жизни
        <br />
        в таком огромном мире.
      </p>

      <p class="mx-auto mt-10 max-w-xl text-lg leading-8 text-stone-500">
        Иногда новая глава начинается с маленького котёнка по имени
        <span class="font-semibold text-amber-700"> Лучик </span>.
      </p>

      <div class="mt-14 flex justify-center">
        <RouterLink
          to="/stories/1"
          class="rounded-full bg-amber-700 px-8 py-4 text-white transition duration-300 hover:-translate-y-1 hover:bg-amber-800 hover:cursor-pointer"
        >
          Познакомиться с Лучиком
        </RouterLink>
      </div>
    </div>
  </section>
</template>
