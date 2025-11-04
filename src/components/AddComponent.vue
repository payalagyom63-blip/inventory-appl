<template>
  <v-container max-width="600">
    <v-card elevation="4" class="mb-6 pa-4">
      <v-card-title>Add New Item</v-card-title>

      <v-form ref="formRef" @submit.prevent="addItem">
        <v-text-field
          label="Name"
          v-model="newItem.name"
          variant="outlined"
          :rules="nameRules"
          required
        />

        <v-text-field
          label="Category"
          v-model="newItem.category"
          variant="outlined"
          :rules="categoryRules"
          required
        />

        <v-text-field
          label="Quantity"
          type="number"
          v-model.number="newItem.quantity"
          variant="outlined"
          :rules="quantityRules"
          required
        />

        <v-text-field
          label="Price"
          type="number"
          v-model.number="newItem.price"
          variant="outlined"
          :rules="priceRules"
          required
        />

        <v-text-field
          label="Supplier"
          v-model="newItem.suppliername"
          variant="outlined"
          :rules="supplierRules"
          required
        />

        <v-btn color="success" type="submit" class="mt-3">Add Item</v-btn>
      </v-form>
    </v-card>
  </v-container>
</template>

<script setup>
import { reactive, ref } from 'vue'
import axios from 'axios'

const formRef = ref(null)

const nameRules = [(v) => !!v ||
'Name is required',
v => /^[A-Za-z\s]+$/.test(v) || 'Only letters and spaces allowed']

const categoryRules = [(v) => !!v ||
'Category is required',
v => /^[A-Za-z\s]+$/.test(v) || 'Only letters and spaces allowed']

const quantityRules = [
  (v) => v !== null && v !== undefined || 'Quantity is required',
  (v) => v >= 0 || 'Quantity must be greater than or equal to 0',
]


const priceRules = [
  (v) => !!v || 'Price is required',
  (v) => v > 0 || 'Price must be greater than 0',
]
const supplierRules = [(v) => !!v || 'Supplier is required', (v) => /^[A-Za-z\s]+$/.test(v) || 'Only letters and spaces allowed' ]


//here, the component emit custom event
const emit = defineEmits(['item-added'])
const API_URL = 'http://localhost:8080/api/inventory/items'

const newItem = reactive({
  name: '',
  category: '',
  quantity: 0,
  price: 0,
  suppliername: '',
})

async function addItem() {
  const { valid } = await formRef.value.validate()

  if (!valid) {
    alert('Please fill out all required fields.')
    return
  }

  try {
    await axios.post(API_URL, newItem)
    //clearls the form field
    Object.assign(newItem, {
      name: '',
      category: '',
      quantity: 0,
      price: 0,
      suppliername: '',
    })
    //validation is reset
    formRef.value.resetValidation()
    //emits telling the parent component to reload its list.
    emit('item-added')
    alert('Item added successfully!')
  } catch (err) {
    console.error('Error adding item:', err)
  }
}
</script>
