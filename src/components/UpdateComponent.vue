<template>
  <v-container max-width = "600">
  <v-card elevation="4" class="mb-6 pa-4">
    <v-card-title>Update</v-card-title>

    <v-form @submit.prevent="updateItem">
      <v-text-field label="Item ID" type="number" v-model.number="updateId" required />
      <v-text-field label="New Quantity" type="number" v-model.number="updateData.quantity" />
      <v-text-field label="New Price" type="number" v-model.number="updateData.price" />
      <v-btn color="primary" type="submit" class="mt-3">Update</v-btn>
    </v-form>
  </v-card>
  </v-container>
</template>

<script setup>
import { ref, reactive } from 'vue'
import axios from 'axios'

const emit = defineEmits(['item-updated'])
const API_URL = 'http://localhost:8080/api/inventory/items'

const updateId = ref(null)
const updateData = reactive({
  price: 0,
  quantity: 0
})

async function updateItem() {
  try {
    await axios.patch(`${API_URL}/${updateId.value}`, updateData)
    emit('item-updated')
    alert('Item updated successfully!')
  } catch (err) {
    console.error('Error updating item:', err)
  }
}
</script>
