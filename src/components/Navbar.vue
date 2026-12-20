<template>
  <nav class="navbar">
    <a href="#" class="logo">
      <span>CAR</span>VIEW.
    </a>

    <div class="nav-links">
      <a href="#home">Home</a>
      <a href="#cars">Collection</a>
      <a href="#about">About us
      </a>
    </div>

    <a href="#cars" class="nav-button">
      Explore Cars <ArrowUpRight :size="16" />
    </a>
  </nav>
</template>

<script setup>
import { ArrowUpRight } from "lucide-vue-next";
</script>