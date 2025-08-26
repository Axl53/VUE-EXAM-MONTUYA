<template>
  <p v-if="itemCount === 0">Cart is empty</p>
  <p v-else>Items in cart: {{ itemCount }}</p>
</template>

<script setup>

defineProps({
  itemCount: Number
})
</script>
