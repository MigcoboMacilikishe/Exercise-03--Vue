<template>
  <article class="card" :class="{ unavailable: !property.available }">
    <div class="card-image-wrap">
      <img :src="property.image" :alt="property.title" class="card-image" />
      <span v-if="!property.available" class="ribbon">Not Available</span>
      <button class="bookmark" type="button" @click="$emit('toggle-bookmark')">
        {{ isBookmarked ? '♥' : '♡' }}
      </button>
    </div>
    <div class="card-body">
      <div class="card-header">
        <h3>{{ property.title }}</h3>
        <p class="price">R {{ property.price.toLocaleString() }}</p>
      </div>
      <p class="location">{{ property.location }}</p>
      <div class="card-meta">
        <span>{{ property.type }}</span>
        <span>{{ property.available ? 'Available' : 'Booked' }}</span>
      </div>
    </div>
  </article>
</template>

<script>
export default {
  name: 'PropertyCard',
  props: {
    property: {
      type: Object,
      required: true,
    },
    isBookmarked: {
      type: Boolean,
      default: false,
    },
  },
  emits: ['toggle-bookmark'],
};
</script>
