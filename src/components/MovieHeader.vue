<template>
    <!-- Part 5 & 7 -->
    <h1>🎬 Movie Library – {{ subtitle }}</h1>
  </template>
  
  <script setup>
  defineProps({
    subtitle: String
  })
  </script>
  
  <style scoped>
  h1 {
    color: rgb(60, 60, 119);
    text-align: center;
    margin-bottom: 20px;
  }
  </style>