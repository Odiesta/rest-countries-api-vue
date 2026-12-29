<script setup lang="ts">
import MenuBar from './components/MenuBar.vue'
import SearchBar from './components/SearchBar.vue'
import DropdownOption from './components/DropdownOption.vue'
import CardCountry from './components/CardCountry.vue'
import ButtonBack from './components/ButtonBack.vue'
</script>

<template>
  <header>
    <MenuBar />
  </header>
  <main class="p-4 mt-8">
    <!-- <SearchBar /> -->
    <!-- <DropdownOption /> -->
    <CardCountry />
    <ButtonBack />
  </main>
</template>
