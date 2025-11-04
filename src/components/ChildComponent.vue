<template>
  <v-container max-width="600">
  <v-card elevation="4">
    <v-card-title > Inventory Items </v-card-title>
    <v-table>
      <thead>
        <tr>
          <th>ID</th>
          <th>Name</th>
          <th>Category</th>
          <th>Quantity</th>
          <th>Price</th>
          <th>Supplier</th>
          <th>Time</th>
          <th>Actions</th>

        </tr>

      </thead>

      <tbody>
        <tr v-for="item in items" :key="item.id">
          <td>{{ item.id }}</td>
          <td>{{ item.name }}</td>
          <td>{{ item.category }}</td>
          <td>{{ item.quantity }}</td>
          <td>{{ item.price }}</td>
          <td>{{ item.suppliername }}</td>
          <td>{{ formatDate(item.time) }}</td>
          <td>
            <v-btn icon="mdi-delete" color="error"  @click="$emit('delete-item', item.id)" />
          </td>
        </tr>
      </tbody>
    </v-table>
  </v-card>
  </v-container>
</template>

<script setup>
defineProps({
  items: {
    type: Array,
    required: true
  }
})

function formatDate(timeString) {
  if (!timeString) return 'N/A'


  return ` ${timeString}`
}

</script>
