<template>
   <div class="movie-card">

    <img
      v-if="pelicula.poster_path"
      :src="'https://image.tmdb.org/t/p/w500' + pelicula.poster_path"
      :alt="pelicula.title"
    >

    <h3>{{ pelicula.title }}</h3>

    <p>{{ pelicula.release_date }}</p>

    <p>{{ pelicula.vote_average }}</p>

    <p>{{ pelicula.overview.slice(0, 150) }}...</p>

    <button  @click="$emit('ver-detalles', pelicula)">
        Ver detalles
    </button>

  </div>
</template>

<script>
export default {
  name: "MovieCard",
  props: ["pelicula"]
}
</script>