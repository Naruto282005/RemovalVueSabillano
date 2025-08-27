<template>
    <div class="movie-container">
      <h2>Movie List</h2>
      
      <!-- Part 2, 6, 8 -->
      <ul>
        <li v-for="movie in movies" 
            :key="movie.title"
            :class="movie.rating >= 4 ? 'top-rated' : 'average-rated'">
          
          {{ movie.title }} - {{ toStars(movie.rating) }}
        </li>
      </ul>
  
      <!-- Part 4 -->
      <p>Average Rating: {{ averageRating }}</p>
    </div>
  </template>
  
  <script setup>
  defineOptions({
    name: 'MovieList'
  })
  import { ref, computed } from 'vue'
  import { toStars } from '../utils.js'
  
  // Movie data
  const movies = ref([
    { title: '365Days', rating: 5 },
    { title: 'Naruto', rating: 4 },
    { title: 'One Piece', rating: 3 },
    { title: 'Ang Probinsyano', rating: 5 },
    { title: 'Yokai', rating: 2 }
  ])
  
  // Computed average rating
  const averageRating = computed(() => {
    let sum = movies.value.reduce((t, m) => t + m.rating, 0)
    return (sum / movies.value.length).toFixed(1)
  })
  </script>
  
  <style scoped>
  /* Part 8 */
  .top-rated {
    color: rgb(131, 117, 26);
    font-weight: bold;
  }
  .average-rated {
    color: gray;
  }
  .movie-container{
    text-align: center;
    border: solid;
    margin-left: 40%;
    margin-right: 40%;

  }
  ul{
    list-style-type: none;
    padding: 0;
  }
  </style>