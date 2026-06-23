<template>
  <section class="catalogue">
    <div class="controls">
      <button @click="showAvailable = !showAvailable">{{ showAvailable ? 'Show all' : 'Show available only' }}</button>
    </div>

    <div class="grid">
      <CourseCard
        v-for="course in filteredCourses"
        :key="course.id"
        :course="course"
        :saved="saved.includes(course.id)"
        @toggle-save="$emit('toggle-save', $event)"
      />
    </div>
  </section>
</template>

<script setup>
import { ref, computed } from 'vue'
import CourseCard from './CourseCard.vue'
import courses from '../data/courses.js'

const props = defineProps({ saved: { type: Array, default: () => [] } })
const showAvailable = ref(false)

const filteredCourses = computed(() => {
  return showAvailable.value ? courses.filter(c => c.available) : courses
})
</script>

<style scoped>
.controls{display:flex;justify-content:flex-end;margin-bottom:12px}
.controls button{background:transparent;border:1px solid var(--muted);padding:8px 12px;border-radius:8px;cursor:pointer}
</style>
