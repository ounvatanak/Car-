<template>
  <div class="modal-overlay" @click.self="$emit('close')">
    <div class="details-modal">
      <button class="close-button" @click="$emit('close')">
        <X :size="22" />
      </button>

      <img :src="car.image" :alt="car.name" />

      <div class="details-content">
        <span class="eyebrow">{{ car.category }} COLLECTION</span>

        <h2>{{ car.name }}</h2>

        <p>{{ car.description }}</p>

        <div class="details-grid">
          <div>
            <small>Brand</small>
            <strong>{{ car.brand }}</strong>
          </div>

          <div>
            <small>Year</small>
            <strong>{{ car.year }}</strong>
          </div>

          <div>
            <small>Top Speed</small>
            <strong>{{ car.speed }}</strong>
          </div>

          <div>
            <small>Engine Power</small>
            <strong>{{ car.power }}</strong>
          </div>

          <div>
            <small>Transmission</small>
            <strong>{{ car.transmission }}</strong>
          </div>

          <div>
            <small>Category</small>
            <strong>{{ car.category }}</strong>
          </div>
        </div>

        <div class="details-price">
          <small>Starting Price</small>
          <strong>${{ car.price.toLocaleString() }}</strong>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { X } from "lucide-vue-next";

defineProps({
  car: {
    type: Object,
    required: true
  }
});

defineEmits(["close"]);
</script>
