<template>
  <Navbar />

  <main>
    <Hero />

    <section id="cars" class="collection-section">
      <div class="section-header">
        <div>
          <span class="eyebrow">OUR COLLECTION</span>
          <h2>Find Your <span>Perfect Drive.</span></h2>
          <p>Explore our handpicked collection of premium automobiles.</p>
        </div>

        <div class="collection-count">
          <strong>{{ filteredCars.length.toString().padStart(2, "0") }}</strong>
          <span>VEHICLES FOUND</span>
        </div>
      </div>

      <div class="filter-area">
        <div class="categories">
          <button
            v-for="category in categories"
            :key="category"
            :class="{ active: selectedCategory === category }"
            @click="selectedCategory = category"
          >
            {{ category }}
          </button>
        </div>

        <div class="search-box">
          <Search :size="18" />
          <input
            v-model="searchQuery"
            type="text"
            placeholder="Search cars..."
          />
        </div>
      </div>

      <div v-if="filteredCars.length" class="car-grid">
        <CarCard
          v-for="car in filteredCars"
          :key="car.id"
          :car="car"
          @view="selectedCar = $event"
        />
      </div>

      <div v-else class="empty-state">
        <Search :size="35" />
        <h3>No cars found</h3>
        <p>Try another search or category.</p>
        <button @click="resetFilters">Clear Filters</button>
      </div>
    </section>

    <section id="about" class="about-section">
      <span class="eyebrow">ABOUT CARVIEW</span>
      <h2>More Than Cars.<br /><span>A Lifestyle.</span></h2>
      <p>
        We bring together exceptional automotive design,
        performance and innovation in one place.
      </p>
    </section>
  </main>

  <footer class="footer">
    <a href="#" class="logo"><span>CAR</span>VIEW.</a>
    <p>© 2026 CARVIEW. All rights reserved.</p>
    <span>DRIVE YOUR DREAM.</span>
  </footer>

  <CarDetails
    v-if="selectedCar"
    :car="selectedCar"
    @close="selectedCar = null"
  />
</template>

<script setup>
import { ref, computed } from "vue";
import { Search } from "lucide-vue-next";

import Navbar from "./components/Navbar.vue";
import Hero from "./components/Hero.vue";
import CarCard from "./components/CarCard.vue";
import CarDetails from "./components/CarDetails.vue";

import { cars } from "./data/cars";

const categories = [
  "All",
  "Sports",
  "Luxury",
  "SUV",
  "Electric"
];

const selectedCategory = ref("All");
const searchQuery = ref("");
const selectedCar = ref(null);

const filteredCars = computed(() => {
  return cars.filter((car) => {
    const matchesCategory =
      selectedCategory.value === "All" ||
      car.category === selectedCategory.value;

    const search = searchQuery.value.toLowerCase();

    const matchesSearch =
      car.name.toLowerCase().includes(search) ||
      car.brand.toLowerCase().includes(search) ||
      car.category.toLowerCase().includes(search);

    return matchesCategory && matchesSearch;
  });
});

function resetFilters() {
  selectedCategory.value = "All";
  searchQuery.value = "";
}
</script>