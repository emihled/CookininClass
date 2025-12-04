<template>
  <div class="cart-item">
    <strong>{{ item.name }}</strong>

    <div class="controls">
      <input
        type="number"
        min="1"
        v-model.number="localQty"
        @change="$emit('update', localQty)"
      />
      <button @click="$emit('remove')">Remove</button>
    </div>

    <p>Line Total: R{{ item.price * item.qty }}</p>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue';

const props = defineProps(['item']);
const localQty = ref(props.item.qty);
defineEmits(['update', 'remove']);

watch(() => props.item.qty, val => localQty.value = val);
</script>

<style>
.cart-item {
  margin-bottom: 1rem;
  padding-bottom: 1rem;
  border-bottom: 1px solid #ddd;
}
.controls {
  display: flex;
  gap: 0.5rem;
  align-items: center;
}
input {
  width: 60px;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  border: 1px solid #ccc;
}
button {
  padding: 0.3rem 0.7rem;
  border-radius: 6px;
  border: none;
  background: #ff6f61;
  color: white;
  cursor: pointer;
}
</style>
