<template>
  <Products />
  <CartSummary :itemCount="products.length" />
</template>

<script setup>
import Products from './components/Products.vue'
import CartSummary from './components/CartSummary.vue'

const products = [
  { name: 'Basketball', price: 1000 },
  { name: 'Frisbee', price: 950 },
  { name: 'Tennis Ball', price: 300 }
]
</script>
