<template>
  <v-container max-width="600">
  <v-card elevation="4" class="mb-6 pa-4">
    <v-card-title>Delete Item</v-card-title>

    <v-form @submit.prevent="deleteItem">
      <v-text-field
      
      label="Enter Item ID to Delete"
      type="number"
      v-model.number="deleteId"
      required
      />

      <v-btn color="error" type="submit" class="mt-3">Delete Item</v-btn>
    </v-form>
  </v-card>
  </v-container>
</template>

<script setup>
import { ref } from 'vue'
import axios from 'axios'

const emit = defineEmits(['item-deleted'])
const API_URL = 'http://localhost:8080/api/inventory/items'
const deleteId = ref(null)

async function deleteItem() {
  if (confirm('Are you sure you want to delete this item?')) {
    try {
      await axios.delete(`${API_URL}/${deleteId.value}`)
      emit('item-deleted')
      deleteId.value = null
      alert('Item deleted successfully!')
    } catch (err) {
      console.error('Error deleting item:', err)
    }
  }
}
</script>
