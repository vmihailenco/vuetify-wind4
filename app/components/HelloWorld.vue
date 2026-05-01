<template>
  <section
    class="mx-auto flex min-h-[calc(100vh-96px)] max-w-[900px] flex-col justify-center px-6 py-12"
  >
    <div class="w-full">
      <img
        alt="Placeholder logo"
        class="mx-auto mb-4 h-[150px] max-w-full object-contain"
        src="@/assets/logo.png"
      />

      <v-select
        label="Select"
        :items="[
          'California',
          'Colorado',
          'Florida',
          'Georgia',
          'Texas',
          'Wyoming',
        ]"
      ></v-select>

      <div class="mb-8 text-center">
        <div
          class="mb-[-0.25rem] text-sm font-light text-zinc-600 dark:text-zinc-300"
        >
          Welcome to
        </div>
        <h1 class="text-5xl font-bold text-zinc-950 dark:text-white">
          Vuetify + Wind4
        </h1>
      </div>

      <div class="grid grid-cols-1 gap-6 sm:grid-cols-2">
        <article
          class="relative col-span-1 overflow-hidden rounded-lg border border-zinc-200 bg-zinc-100/80 p-4 shadow-sm dark:border-zinc-700 dark:bg-zinc-800/70 sm:col-span-2"
        >
          <img
            alt=""
            aria-hidden="true"
            class="pointer-events-none absolute inset-y-0 right-0 h-full w-1/2 object-cover object-top opacity-20"
            src="https://cdn.vuetifyjs.com/docs/images/one/create/feature.png"
          />

          <div class="relative flex items-center gap-4">
            <span
              aria-hidden="true"
              class="mdi mdi-rocket-launch-outline grid size-[60px] shrink-0 place-items-center rounded-full bg-zinc-200 text-3xl text-zinc-700 dark:bg-zinc-700 dark:text-zinc-100"
            />

            <div>
              <h2 class="text-2xl font-bold text-zinc-950 dark:text-white">
                Get started
              </h2>

              <p
                class="mt-1 text-base leading-7 text-zinc-600 dark:text-zinc-300"
              >
                Change this page by updating
                <kbd
                  class="rounded bg-zinc-200 px-1.5 py-0.5 font-mono text-sm text-zinc-800 dark:bg-zinc-700 dark:text-zinc-100"
                  >{{ `<HelloWorld />` }}</kbd
                >
                in
                <kbd
                  class="rounded bg-zinc-200 px-1.5 py-0.5 font-mono text-sm text-zinc-800 dark:bg-zinc-700 dark:text-zinc-100"
                  >components/HelloWorld.vue</kbd
                >.
              </p>
            </div>
          </div>
        </article>

        <a
          v-for="link in links"
          :key="link.href"
          class="group flex min-h-[124px] items-center gap-4 rounded-lg border border-zinc-200 bg-zinc-100/80 p-4 text-left shadow-sm transition hover:-translate-y-0.5 hover:border-zinc-300 hover:bg-zinc-100 focus-visible:outline-2 focus-visible:outline-offset-2 focus-visible:outline-blue-500 dark:border-zinc-700 dark:bg-zinc-800/70 dark:hover:border-zinc-600 dark:hover:bg-zinc-800"
          :href="link.href"
          rel="noopener noreferrer"
          target="_blank"
          :title="link.title"
        >
          <span
            aria-hidden="true"
            :class="[
              'mdi grid size-[60px] shrink-0 place-items-center rounded-full bg-zinc-200 text-3xl text-zinc-700 dark:bg-zinc-700 dark:text-zinc-100',
              link.icon,
            ]"
          />

          <span class="min-w-0 flex-1">
            <span
              class="flex items-center gap-2 text-base font-semibold text-zinc-950 dark:text-white"
            >
              {{ link.title }}
              <span
                aria-hidden="true"
                class="mdi mdi-open-in-new text-sm opacity-0 transition group-hover:opacity-100"
              />
            </span>

            <span
              class="mt-1 block text-sm leading-6 text-zinc-600 dark:text-zinc-300"
            >
              {{ link.subtitle }}
            </span>
          </span>
        </a>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
const links = [
  {
    href: "https://vuetifyjs.com/",
    icon: "mdi-text-box-outline",
    subtitle: "Learn about all things Vuetify in our documentation.",
    title: "Documentation",
  },
  {
    href: "https://vuetifyjs.com/introduction/why-vuetify/#feature-guides",
    icon: "mdi-star-circle-outline",
    subtitle: "Explore available framework Features.",
    title: "Features",
  },
  {
    href: "https://vuetifyjs.com/components/all",
    icon: "mdi-widgets-outline",
    subtitle: "Discover components in the API Explorer.",
    title: "Components",
  },
  {
    href: "https://discord.vuetifyjs.com",
    icon: "mdi-account-group-outline",
    subtitle: "Connect with Vuetify developers.",
    title: "Community",
  },
];
</script>
