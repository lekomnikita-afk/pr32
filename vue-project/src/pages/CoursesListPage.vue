<template>
  <div class="page">
    <h1>Каталог курсов</h1>

    <div class="filters">
      <button :class="{ active: currentCategory === 'all' }" @click="setCategory('all')">Все</button>
      <button :class="{ active: currentCategory === 'frontend' }" @click="setCategory('frontend')">Frontend</button>
      <button :class="{ active: currentCategory === 'backend' }" @click="setCategory('backend')">Backend</button>
    </div>

    <!-- Спиннер загрузки -->
    <div v-if="isLoading" class="spinner">Загрузка курсов...</div>

    <!-- Список курсов -->
    <div v-else class="courses-grid">
      <div v-for="course in filteredCourses" :key="course.id" class="card">
        <h3>{{ course.title }}</h3>
        <p>Категория: <strong>{{ course.category }}</strong></p>
        <RouterLink :to="`/courses/${course.id}`" class="btn">Подробнее</RouterLink>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { courses } from '../data/courses'

const route = useRoute()
const router = useRouter()
const isLoading = ref(true)

const currentCategory = computed(() => route.query.category || 'all')

const filteredCourses = computed(() => {
  if (currentCategory.value == 'all') return courses
  return courses.filter(c => c.category == currentCategory.value)
})

const setCategory = (category) => {
  router.push({ path: '/courses', query: { category } })
}

onMounted(() => {
  setTimeout(() => {
    isLoading.value = false
  }, 1000)
})
</script>

<style scoped>
.filters button { padding: 0.5rem 1rem; margin-right: 0.5rem; cursor: pointer; border: 1px solid #ccc; background: #fff; }
.filters button.active { background: #42b983; color: white; border-color: #42b983; }
.spinner { margin: 2rem 0; font-weight: bold; color: #42b983; }
.courses-grid { display: flex; gap: 1rem; margin-top: 1.5rem; flex-wrap: wrap; }
.card { border: 1px solid #ddd; padding: 1rem; border-radius: 6px; width: 250px; }
.btn { display: inline-block; margin-top: 0.5rem; padding: 0.4rem 0.8rem; background: #42b983; color: white; text-decoration: none; border-radius: 4px; }
</style>
