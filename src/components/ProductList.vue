<template>
  <div>
    <h2>Products</h2>
    <ul>
      <li v-for="(p,i) in products" :key="i" :class="p.price>=1000?'expensive':'affordable'">
        {{ p.name }}
        <span v-if="showPrices">{{ toUsd(p.price) }}</span>
      </li>
    </ul>
    <p>Total Price: {{ toUsd(total) }}</p>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue'
import { toUsd } from '../helpers'

const products = ref([{name:'Basketball',price:1000},{name:'Frisbee',price:950}])
const showPrices = ref(true)
const total = computed(()=>products.value.reduce((s,p)=>s+p.price,0))
</script>

<style scoped>
.expensive{color:red;font-weight:bold}
.affordable{color:green}
</style>
