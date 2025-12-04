<template>
  <div :class="['app', darkMode ? 'dark' : 'light']">
    <header>
      <h1>Class Chef</h1>
      <button class="dark-toggle" @click="darkMode = !darkMode">
        {{ darkMode ? '☀️ Light Mode' : '🌙 Dark Mode' }}
      </button>
    </header>

    <StepNavigation :step="step" @change-step="step = $event" />

    <div v-if="step === 1" class="main">
      <CourseCatalogue
        :courses="courses"
        :cart="cart"
        :favorites="favorites"
        @add-to-cart="addToCart"
        @toggle-favorite="toggleFavorite"
      />
    </div>

    <div v-if="step === 2">
      <CartPanel
        :cart="cart"
        @update-qty="updateQty"
        @remove-item="removeItem"
        @clear-cart="clearCart"
      />
    </div>

    <div v-if="step === 3" class="checkout">
      <h2>Checkout Summary</h2>
      <ul>
        <li v-for="item in cart" :key="item.id">
          {{ item.name }} x {{ item.qty }} = R{{ item.price * item.qty }}
        </li>
      </ul>
      <p>Subtotal: R{{ subtotal }}</p>
      <p>Tax: R{{ tax }}</p>
      <p>Total: R{{ total }}</p>
    </div>
  </div>
</template>

<script setup>
import { ref, watch, computed } from 'vue';
import { courses } from './data/courses';
import CourseCatalogue from './components/CourseCatalogue.vue';
import CartPanel from './components/CartPanel.vue';
import StepNavigation from './components/StepNavigation.vue';

const step = ref(1);
const darkMode = ref(false);

const cart = ref(JSON.parse(localStorage.getItem('cart') || '[]'));
const favorites = ref(JSON.parse(localStorage.getItem('favorites') || '[]'));

watch(cart, () => {
  localStorage.setItem('cart', JSON.stringify(cart.value));
}, { deep: true });

watch(favorites, () => {
  localStorage.setItem('favorites', JSON.stringify(favorites.value));
}, { deep: true });

// Add course to cart & decrease available seats instantly
function addToCart(course) {
  if (course.seats <= 0) return;
  const inCart = cart.value.find(i => i.id === course.id);
  if (!inCart) cart.value.push({ ...course, qty: 1 });
  else inCart.qty++;
  course.seats--;
}

// Toggle favorites
function toggleFavorite(courseId) {
  const idx = favorites.value.indexOf(courseId);
  if (idx === -1) favorites.value.push(courseId);
  else favorites.value.splice(idx, 1);
}

// Update cart qty
function updateQty(id, qty) {
  const item = cart.value.find(i => i.id === id);
  if (item) item.qty = qty;
}

// Remove from cart
function removeItem(id) {
  const item = cart.value.find(i => i.id === id);
  if (!item) return;
  // restore seats
  const course = courses.find(c => c.id === id);
  if (course) course.seats += item.qty;
  cart.value = cart.value.filter(i => i.id !== id);
}

// Clear cart
function clearCart() {
  cart.value.forEach(item => {
    const course = courses.find(c => c.id === item.id);
    if (course) course.seats += item.qty;
  });
  cart.value = [];
}

// Computed totals
const subtotal = computed(() =>
  cart.value.reduce((sum, i) => sum + i.price * i.qty, 0)
);
const tax = computed(() => (subtotal.value * 0.1).toFixed(2));
const total = computed(() => (subtotal.value + Number(tax.value)).toFixed(2));
</script>

<style>
:root {
  --bg-light: #f9f9f9;
  --bg-dark: #1e1e1e;
  --text-light: #333;
  --text-dark: #eee;
  --card-bg-light: #fff;
  --card-bg-dark: #2c2c2c;
  --accent: #ff6f61;
}

.app {
  font-family: sans-serif;
  min-height: 100vh;
  padding: 1rem;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.dark-toggle {
  padding: 0.5rem 1rem;
  border-radius: 6px;
  border: none;
  cursor: pointer;
  background: var(--accent);
  color: white;
}

.light {
  background: var(--bg-light);
  color: var(--text-light);
}

.dark {
  background: var(--bg-dark);
  color: var(--text-dark);
}

.main {
  display: flex;
  gap: 2rem;
}
@media (max-width: 768px) {
  .main { flex-direction: column; }
}
</style>
