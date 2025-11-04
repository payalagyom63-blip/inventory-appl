<template>
  <v-app>
    <v-main>
      <v-container max-width="600">
      <h1 class="text-center mb-6">Inventory Management System</h1>


      <Add @item-added="loadInventories" />

      <Update @item-updated="loadInventories" />

      <Delete @item-deleted="loadInventories" />
      <FetchComponent />
      <Child :items="inventories" @delete-item="deleteItem" />
      </v-container>
    </v-main>
  </v-app>

</template>

<script setup>
import { ref, onMounted } from 'vue'
import axios from 'axios'

import FetchComponent from './FetchComponent.vue'
import Add from './AddComponent.vue'
import Update from './UpdateComponent.vue'
import Delete from './DeleteComponent.vue'
import Child from './ChildComponent.vue'


const API_URL = 'http://localhost:8080/api/inventory/items'

const inventories = ref([])

// Load
async function loadInventories() {
  try {
    const res = await axios.get(API_URL)
    inventories.value = res.data
  } catch (err) {
    console.error('Error loading inventories:', err)
  }
}


async function deleteItem(id) {
  if (confirm('Are you sure you want to delete this item?')) {
    try {
           await axios.delete(`${API_URL}/${id}`)
          await loadInventories()
          alert('Item deleted successfully!')
    }catch (err) {
      console.error('Error deleting item:', err)
    }
  }
}

onMounted(loadInventories)
</script>
