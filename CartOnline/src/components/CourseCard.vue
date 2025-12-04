<template>
  <div class="card">
    <div v-if="remainingSeats <= 0" class="badge">Sold Out</div>

    <h3>{{ course.name }}</h3>
    <p>R{{ course.price }}</p>
    <p>Seats left: {{ remainingSeats }}</p>

    <div class="actions">
      <button :disabled="remainingSeats <= 0" @click="$emit('add')">
        {{ remainingSeats <= 0 ? "Unavailable" : "Add to Cart" }}
      </button>

      <span
        class="heart"
        :class="{ favorited: isFavorited }"
        @click="$emit('toggle-favorite', course.id)"
      >
        ❤️
      </span>
    </div>
  </div>
</template>

<script setup>
import { computed } from 'vue';

const props = defineProps(['course', 'cart', 'favorites']);
defineEmits(['add', 'toggle-favorite']);

const inCart = computed(() => props.cart.find(i => i.id === props.course.id));
const remainingSeats = computed(() =>
  props.course.seats
);

const isFavorited = computed(() => props.favorites.includes(props.course.id));
</script>

<style>
.card {
  position: relative;
  background: var(--card-bg-light);
  padding: 1rem;
  border-radius: 6px;
  box-shadow: 0 3px 6px rgba(0,0,0,0.1);
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
}
.dark .card {
  background: var(--card-bg-dark);
}

.badge {
  position: absolute;
  top: 10px;
  right: 10px;
  background: #b00000;
  color: white;
  padding: 0.2rem 0.5rem;
  border-radius: 4px;
  font-size: 0.8rem;
}

.actions {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

button {
  padding: 0.4rem 0.8rem;
  border: none;
  border-radius: 6px;
  background: var(--accent);
  color: white;
  cursor: pointer;
}
button:disabled {
  background: #aaa;
  cursor: not-allowed;
}

.heart {
  cursor: pointer;
  font-size: 1.5rem;
  transition: transform 0.2s;
}
.heart:hover {
  transform: scale(1.2);
}
.favorited {
  color: red;
}
</style>
