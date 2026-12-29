<script setup lang="ts">
import { MagnifyingGlassIcon } from '@heroicons/vue/24/outline'
</script>

<template>
  <div class="bg-white drop-shadow-sm px-8 py-4 rounded-lg relative">
    <input type="text" placeholder="Search for a country..." class="w-full ml-8" />
    <MagnifyingGlassIcon class="h-6 w-6 absolute left-6 top-1/2 -translate-y-1/2 text-grey-300" />
  </div>
</template>
