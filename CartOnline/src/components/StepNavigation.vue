<template>
  <div class="steps">
    <button
      v-for="n in 3"
      :key="n"
      :class="{ active: step === n }"
      @click="$emit('change-step', n)"
    >
      Step {{ n }}
    </button>
  </div>
</template>

<script setup>
defineProps({ step: Number });
defineEmits(["change-step"]);
</script>

<style>
.steps {
  margin-bottom: 1rem;
  display: flex;
  gap: 1rem;
}
.steps button {
  padding: 0.5rem 1rem;
  border: 1px solid var(--accent);
  border-radius: 6px;
  background: none;
  cursor: pointer;
  color: inherit;
}
.steps button.active {
  background: var(--accent);
  color: white;
}
</style>
