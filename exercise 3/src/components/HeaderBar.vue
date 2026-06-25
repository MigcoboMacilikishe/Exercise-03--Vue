<template>
  <header class="hero">
    <div>
      <p class="eyebrow">Cape Town short stays</p>
      <h1>{{ title }}</h1>
    </div>
    <div class="hero-stats">
      <div>
        <strong>{{ totalCount }}</strong>
        <span>Total</span>
      </div>
      <div>
        <strong>{{ activeCount }}</strong>
        <span>Available</span>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'HeaderBar',
  props: {
    title: {
      type: String,
      required: true,
    },
    totalCount: {
      type: Number,
      required: true,
    },
    activeCount: {
      type: Number,
      required: true,
    },
  },
};
</script>
