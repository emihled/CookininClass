<template>
  <div class="cart">
    <h2>Your Cart</h2>
    <p v-if="cart.length === 0" class="empty">
      Your cart is empty! 🍳
    </p>

    <transition-group name="fade" tag="div">
      <CartItem
        v-for="item in cart"
        :key="item.id"
        :item="item"
        @update="(qty) => $emit('update-qty', item.id, qty)"
        @remove="() => $emit('remove-item', item.id)"
      />
    </transition-group>

    <div v-if="cart.length" class="summary">
      <p>Subtotal: R{{ subtotal }}</p>
      <p>Tax (10%): R{{ tax }}</p>
      <h3>Total: R{{ total }}</h3>

      <button class="clear-btn" @click="confirmClear">Clear Cart</button>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';
import CartItem from './CartItem.vue';

const props = defineProps(['cart']);
const emit = defineEmits(['update-qty', 'remove-item', 'clear-cart']);

const subtotal = computed(() => props.cart.reduce((sum, i) => sum + i.price * i.qty, 0));
const tax = computed(() => (subtotal.value * 0.1).toFixed(2));
const total = computed(() => (subtotal.value + Number(tax.value)).toFixed(2));

function confirmClear() {
  if (confirm('Are you sure you want to clear the cart?')) {
    emit('clear-cart');
  }
}
</script>

<style>
.cart {
  width: 500px;
  padding-left: 1.5rem;
}

.empty {
  border: 1px dashed #ccc;
  padding: 1rem;
  border-radius: 6px;
  text-align: center;
  margin-bottom: 1rem;
}

.summary {
  margin-top: 1rem;
}

.clear-btn {
  padding: 0.5rem 1rem;
  background: #b00000;
  color: white;
  border: none;
  border-radius: 6px;
  cursor: pointer;
}

.fade-enter-active, .fade-leave-active {
  transition: all 0.3s ease;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>
