<template>
  <div id="app">
    <header-component :wishlistCount="wishlist.length" />
    <main class="container">
      <Catalogue :saved="wishlist" @toggle-save="toggleSave" />
    </main>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import headerComponent from './components/Header.vue'
import Catalogue from './components/Catalogue.vue'

const wishlist = ref([])

function toggleSave(courseId) {
  const idx = wishlist.value.indexOf(courseId)
  if (idx === -1) wishlist.value.push(courseId)
  else wishlist.value.splice(idx, 1)
}
</script>

<style>
/* small root-level styles if needed */
#app{min-height:100vh}
</style>
