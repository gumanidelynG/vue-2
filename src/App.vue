<template>
  <div class="container mt-5">
    <div class="card shadow-sm">
      <div class="card-body">
        <h2 class="card-title mb-4 text-center text-primary">
         Registration Form
        </h2>
       
        <!-- FORM -->
        <form @submit.prevent="handleSubmit">
          <div class="mb-3">
            <label for="name" class="form-label fw-bold">Name</label>
            <input
              id="name"
              type="text"
              v-model="formData.name"
              placeholder="Enter your name"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="email" class="form-label fw-bold">Email </label>
            <input
              id="email"
              type="email"
              v-model="formData.email"
              placeholder="Enter your email"
              class="form-control"
            />
          </div>
          <div class="mb-3">
            <label for="age" class="form-label fw-bold">Age </label>
            <input
              id="age"
              type="int"
              v-model="formData.age"
              placeholder="Enter your age"
              class="form-control"
            />
          </div>

          <button type="submit" class="btn btn-primary w-100">
            Submit
          </button>
        </form>
        <!-- LIVE PREVIEW -->
        <div class="alert alert-secondary mt-4">
          <h5 class="alert-heading mb-2">Live Preview</h5>
          <p class="mb-1"><strong>Name:</strong> {{ formData.name }}</p>
          <p class="mb-0"><strong>Email:</strong> {{ formData.email }}</p>
          <p class="mb-0"><strong>Age:</strong> {{ formData.age }}</p>

        </div>
      </div>
    </div>
  </div>
</template>




<script setup>
import { ref, onMounted, watch } from 'vue'

const formData = ref({
  name: '',
  email: '',
  age: ''
})

onMounted(() => {
  const saved = localStorage.getItem('formData')
  if (saved) {
    try {
      formData.value = JSON.parse(saved)
    } catch {
      console.warn('Invalid JSON found in localStorage.')
    }
  }
})

watch(
  formData,
  (newValue) => {
    localStorage.setItem('formData', JSON.stringify(newValue))
  },
  { deep: true } 
)
function handleSubmit() {
  console.log('Form submitted:', formData.value)
  alert('Form submitted successfully! Local data cleared.')
  localStorage.removeItem('formData')
  formData.value = { name: '', email: '',age: '' }
}
</script>

<style scoped>
.card {
  max-width: 500px;
  margin: 0 auto;
  border-radius: 1rem;
}
</style>