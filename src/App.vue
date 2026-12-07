<!-- src/App.vue -->
<!-- boilerplate code for CRUD operations -->

<script setup lang>
import { ref, onMounted } from 'vue'
import axios from 'axios'

// Configure remote API endpoints
const API_BASE = `${(import.meta.env.VITE_API_URL || 'http://localhost:8000').replace(/\/$/, '')}/items`

const accounts = ref([])
const form = ref({ id: null, username: '', email: '', password: '' })
const isEditing = ref(false)
const errorMessage = ref('')

// Fetch all existing accounts (READ)
async function loadAccounts() {
  try {
    errorMessage.value = ''
    const response = await axios.get(`${API_BASE}/`)
    accounts.value = response.data
  } catch (error) {
    errorMessage.value = `Load failed: ${JSON.stringify(error.response?.data?.detail || error.message)}`
  }
}

// Create new accounts (CREATE)
async function createAccounts() {
  try {
    errorMessage.value = ''
    await axios.post(`${API_BASE}/`, {
      username: form.value.username,
      email: form.value.email,
      password: form.value.password
    })
    resetForm()
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Create failed: ${JSON.stringify(error.response?.data?.detail || error.message)}`
  }
}

// Update existing account (UPDATE)
async function updateAccounts() {
  try {
    errorMessage.value = ''
    await axios.put(`${API_BASE}/${form.value.id}`, {
      username: form.value.username,
      email: form.value.email,
      password: form.value.password
    })
    resetForm()
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Update failed: ${JSON.stringify(error.response?.data?.detail || error.message)}`
  }
}

// Delete account (DELETE)
async function deleteAccounts(id) {
  try {
    errorMessage.value = ''
    await axios.delete(`${API_BASE}/${id}`)
    await loadAccounts()
  } catch (error) {
    errorMessage.value = `Delete failed: ${JSON.stringify(error.response?.data?.detail || error.message)}`
  }
}

// Prepare form for editing
function editAccounts(account) {
  form.value = { ...account }
  isEditing.value = true
}

// Reset form
function resetForm() {
  form.value = { id: null, username: '', email: '', password: '' }
  isEditing.value = false
}

onMounted(loadAccounts)
</script>

<template>
  <div class="crud-container">
    <h2>Account Maker</h2>

    <!-- Form -->
    <form @submit.prevent="isEditing ? updateAccounts() : createAccounts()">
      <input v-model="form.username" placeholder="Username" required />
      <input v-model="form.email" type="email" placeholder="Email" required />
      <input v-model="form.password" type="password" placeholder="Password" required />

      <button type="submit">
        {{ isEditing ? 'Update Account' : 'Create Account' }}
      </button>

      <button type="button" v-if="isEditing" @click="resetForm">
        Cancel
      </button>
    </form>

    <!-- Account List -->
    <ul>
      <li v-for="a in accounts" :key="a.id">
        {{ a.username }} — <strong>{{ a.email }}</strong> — {{ a.password }}
        <button @click="editAccounts(a)">Edit</button>
        <button @click="deleteAccounts(a.id)">Delete</button>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.crud-container {
  max-width: 500px;
  margin: auto;
  font-family: sans-serif;
}
form {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 20px;
}
button {
  margin-right: 8px;
}
</style>
