<template>
  <div class="page">
    <div v-if="course">
      <h1>{{ course.title }}</h1>
      <nav class="tabs">
        <RouterLink :to="`/courses/${course.id}/description`">Описание</RouterLink> |
        <RouterLink :to="`/courses/${course.id}/program`">Программа</RouterLink> |
        <RouterLink :to="`/courses/${course.id}/reviews`">Отзывы</RouterLink>
      </nav>
      <div class="tab-content">
        <RouterView />
      </div>
    </div>

    <div v-else>
      <h2>Курс не найден</h2>
    </div>

    <RouterLink to="/courses" class="btn-back">← Назад к списку</RouterLink>
  </div>
</template>

<script setup>
import { computed, provide } from 'vue'
import { useRoute } from 'vue-router'
import { courses } from '../data/courses'

const route = useRoute()
const course = computed(() => courses.find(c => c.id === Number(route.params.id)))

provide('course', course)
</script>

<style scoped>
.tabs { margin: 1rem 0; }
.tabs a { text-decoration: none; color: #42b983; font-weight: bold; margin: 0 0.5rem; }
.tabs a.router-link-active { text-decoration: underline; color: #2c3e50; }
.tab-content { padding: 1rem; border: 1px solid #eee; border-radius: 6px; margin-bottom: 1rem; }
.btn-back { display: inline-block; margin-top: 1rem; color: #555; }
</style>
