<template>
  <div v-if="course">
    <div v-for="(review, index) in course.reviews" :key="index" class="review">
      <strong>{{ review.author }}</strong> (Оценка: {{ review.rating }}/5):
      <p>{{ review.text }}</p>
    </div>
  </div>
</template>
<script setup>
import { inject } from 'vue'
const course = inject('course')
</script>
