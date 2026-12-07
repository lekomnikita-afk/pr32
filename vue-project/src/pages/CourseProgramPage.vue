<template>
  <ol v-if="course">
    <li v-for="(item, index) in course.program" :key="index">{{ item }}</li>
  </ol>
</template>
<script setup>
import { inject } from 'vue'
const course = inject('course')
</script>
