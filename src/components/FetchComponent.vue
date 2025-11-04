<template>
  <v-container max-width = "600">
  <v-card elevation="4" class="mb-6 pa-4">
    <v-card-title>Detail View by ID</v-card-title>

    <v-form @submit.prevent="fetchItemById">
      <v-text-field
        label="Enter Item ID"
        type="number"
        v-model.number="itemId"
        required
      />
      <v-btn color="primary" type="submit" class="mt-3">Fetch Item</v-btn>
    </v-form>

    <v-divider class="my-4"></v-divider>

    <div v-if="item" class="pa-2">
      <h3>Item Details</h3>
      <p>{{item.id }}</p>
      <p>Name:{{item.name }}</p>
      <p>Category: {{ item.category }}</p>
      <p>Quantity: {{ item.quantity }}</p>
      <p>Price:{{ item.price }}</p>
      <p>Supplier: {{ item.suppliername }}</p>
    </div>

    <div v-else-if="notFound" class="text-error">Item not found.</div>
  </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const API_URL = 'http://localhost:8080/api/inventory/items'

const itemId = ref(null)
const item = ref(null)
const notFound = ref(false)

async function fetchItemById() {
  try {
    const res = await axios.get(`${API_URL}/${itemId.value}`)
    item.value = res.data
    notFound.value = false
  } catch (err) {
    console.error('Error fetching item:', err)
    item.value = null
    notFound.value = true
  }
}
</script>
