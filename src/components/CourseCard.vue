<template>
  <article class="card">
    <div class="meta">
      <div>
        <div class="title">{{ course.title }}</div>
        <div class="sub">by {{ course.chef }} · {{ course.level }}</div>
      </div>
      <div>
        <div :class="['badge', !course.available ? 'sold' : '']">{{ course.available ? 'Available' : 'Sold Out' }}</div>
      </div>
    </div>

    <div class="desc">{{ course.description }}</div>

    <div class="meta">
      <div class="price">{{ formatPrice(course.price) }}</div>
      <div>
        <button class="save-btn" :class="{ saved: saved }" @click="onSave" :disabled="!course.available">
          {{ saved ? 'Saved' : 'Save' }}
        </button>
      </div>
    </div>
  </article>
</template>

<script setup>
import { computed } from 'vue'
const props = defineProps({
  course: { type: Object, required: true },
  saved: { type: Boolean, default: false }
})
const emit = defineEmits(['toggle-save'])

function onSave() {
  emit('toggle-save', props.course.id)
}

function formatPrice(n){
  try{
    return new Intl.NumberFormat(undefined, { style:'currency', currency:'USD' }).format(n)
  }catch(e){
    return '$' + n
  }
}
</script>

<style scoped>
.title{font-weight:700}
.sub{font-size:0.9rem;color:var(--muted)}
.desc{font-size:0.95rem;color:#333}
</style>
