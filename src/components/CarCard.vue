<template>
  <article class="car-card">
    <div class="car-image">
      <img :src="car.image" :alt="car.name" />

      <span class="car-category">
        {{ car.category }}
      </span>
    </div>

    <div class="car-info">
      <div class="car-heading">
        <div>
          <small>{{ car.brand }} · {{ car.year }}</small>
          <h3>{{ car.name }}</h3>
        </div>

        <span class="car-arrow">
          <ArrowUpRight :size="20" />
        </span>
      </div>

      <div class="car-specs">
        <span>
          <Gauge :size="15" />
          {{ car.speed }}
        </span>

        <span>
          <Zap :size="15" />
          {{ car.power }}
        </span>
      </div>

      <div class="car-footer">
        <div>
          <small>Starting price</small>
          <strong>${{ car.price.toLocaleString() }}</strong>
        </div>

        <button @click="$emit('view', car)">
          View Details
        </button>
      </div>
    </div>
  </article>
</template>

<script setup>
import { ArrowUpRight, Gauge, Zap } from "lucide-vue-next";

defineProps({
  car: {
    type: Object,
    required: true
  }
});

defineEmits(["view"]);
</script>