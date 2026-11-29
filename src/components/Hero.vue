<template>
  <section id="home" class="hero">
    <div class="hero-content">
      <span class="eyebrow">
        <span class="dot"></span>
        THE ART OF AUTOMOTIVE
      </span>

      <h1>
        DRIVE YOUR
        <span>DREAM.</span>
      </h1>

      <p>
        Discover exceptional cars. Explore extraordinary designs.
        Find the perfect vehicle for your journey.
      </p>

      <a href="#cars" class="primary-button">
        Explore Collection
        <ArrowUpRight :size="18" />
      </a>

      <div class="hero-stats">
        <div>
          <strong>06+</strong>
          <small>Premium Cars</small>
        </div>
        <div>
          <strong>05</strong>
          <small>Categories</small>
        </div>
        <div>
          <strong>100%</strong>
          <small>Passion</small>
        </div>
      </div>
    </div>

    <div class="hero-image">
      <img
        src="https://images.unsplash.com/photo-1503376780353-7e6692767b70?w=1600"
        alt="Porsche sports car"
      />
      <div class="image-caption">
        <span>01 / FEATURED</span>
        <strong>PORSCHE 911</strong>
      </div>
    </div>
  </section>
</template>

<script setup>
import { ArrowUpRight } from "lucide-vue-next";
</script>