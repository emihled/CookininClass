<template>
  <div class="catalogue">
    <h2>Courses</h2>
    <input
      v-model="search"
      placeholder="Search courses..."
      class="search-bar"
    />

    <div class="grid">
      <CourseCard
        v-for="course in filtered"
        :key="course.id"
        :course="course"
        :cart="cart"
        :favorites="favorites"
        @add="() => $emit('add-to-cart', course)"
        @toggle-favorite="(id) => $emit('toggle-favorite', id)"
      />
    </div>
  </div>
</template>

<script setup>
import { ref, computed } from 'vue';
import CourseCard from './CourseCard.vue';

const props = defineProps(['courses', 'cart', 'favorites']);
defineEmits(['add-to-cart', 'toggle-favorite']);

const search = ref('');

const filtered = computed(() =>
  props.courses.filter(c =>
    c.name.toLowerCase().includes(search.value.toLowerCase())
  )
);
</script>

<style>
.catalogue {
  flex: 1;
}
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(500px, 1fr));
  gap: 1rem;
}
.search-bar {
  width: 100%;
  padding: 0.6rem;
  margin-bottom: 1rem;
  border-radius: 6px;
  border: 1px solid #ccc;
}
</style>
