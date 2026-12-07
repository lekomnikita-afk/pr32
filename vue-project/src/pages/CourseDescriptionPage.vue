<template>
  <p v-if="course">{{ course.description }}</p>
</template>
<script setup>
import { inject } from 'vue'
const course = inject('course')
</script>
