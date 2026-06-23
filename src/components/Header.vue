<template>
  <header class="header container">
    <h1>Cooking Masterclass</h1>
    <div class="wishlist">Wishlist <span class="count">{{ wishlistCount }}</span></div>
  </header>
</template>

<script setup>
const props = defineProps({
  wishlistCount: { type: Number, default: 0 }
})
</script>

<style scoped>
.header{padding-top:18px;padding-bottom:18px}
.header h1{font-size:1.4rem}
.wishlist{font-size:0.95rem}
</style>
