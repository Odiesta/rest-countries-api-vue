<script setup lang="ts">
import { ChevronDownIcon } from '@heroicons/vue/24/outline'
import { Popover, PopoverButton, PopoverPanel } from '@headlessui/vue'
</script>

<template>
  <Popover class="relative mt-10 w-1/2">
    <PopoverButton
      class="p-3 bg-white drop-shadow-xl flex justify-between w-full rounded-xl text-preset-6-regular"
    >
      Filter by region <ChevronDownIcon class="h-4 w-4 text-grey-950" />
    </PopoverButton>

    <PopoverPanel class="absolute top-12 z-10 bg-white w-full rounded-lg drop-shadow-xl">
      <div class="flex flex-col text-preset-6-regular text-grey-950">
        <a href="/africa" class="px-4 py-2">Africa</a>
        <a href="/america" class="px-4 py-2">America</a>
        <a href="/asia" class="px-4 py-2">Asia</a>
        <a href="/europe" class="px-4 py-2">Europe</a>
        <a href="/oceania" class="px-4 py-2">Oceania</a>
      </div>
    </PopoverPanel>
  </Popover>
</template>
