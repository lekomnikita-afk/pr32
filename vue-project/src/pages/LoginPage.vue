<template>
  <div class="page">
    <h2>Вход в систему</h2>
    <form @submit.prevent="login">
      <input v-model="password" type="password" placeholder="Введите пароль (1234)" />
      <button type="submit">Войти</button>
    </form>
    <p v-if="error" style="color: red;">{{ error }}</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter, useRoute } from 'vue-router'

const password = ref('')
const error = ref('')
const router = useRouter()
const route = useRoute()

const login = () => {
  if (password.value === '1234') {
    localStorage.setItem('authToken', 'demo')
    const redirectPath = route.query.redirect || '/dashboard'
    router.push(redirectPath)
  } else {
    error.value = 'Неверный пароль! Введите 1234'
  }
}
</script>
