<template>
  <div>
    <h2>Products</h2>
    <ul>
      <li v-for="(p, i) in products" :key="i" :class="p.price >= 1000 ? 'expensive' : 'affordable'">
        {{ p.name }}
        <span v-if="showPrices">{{ formatCurrency(p.price) }}</span>
      </li>
    </ul>
    <p>Total Price: {{ formatCurrency(total) }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'

// Sample products data
const products = ref([
  { name: 'Basketball', price: 1000 },
  { name: 'Frisbee', price: 950 },
  { name: 'Tennis Ball', price: 300 }
])

// Show prices toggle
const showPrices = ref(true)

// Total price computation
const total = computed(() => products.value.reduce((s, p) => s + p.price, 0))

// Helper function to format currency
function formatCurrency(amount) {
  return '$' + amount.toFixed(2)
}
</script>

<style scoped>
.expensive {
  color: red;
  font-weight: bold;
}
.affordable {
  color: green;
}
</style>
