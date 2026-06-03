

<script>
import MovieCard from './components/MovieCard.vue';



export default {
  name: 'App',
  components: {
    MovieCard
  },

  data() {
    return {
      busqueda:'',
      genero: 'todos',
      peliculas:[],
      peliculaSeleccionada: null,
      favoritos: [],
      generos:[]
      // peliculas: [
      //   {
      //     id: 1,
      //     title: 'The Matrix',
      //     year: 1999,
      //     genre: 'Acción'
      //   },
      //   {
      //     id: 2,
      //     title: 'Interstellar',
      //     year: 2014,
      //     genre: 'Ciencia Ficción'
      //   },
      //   {
      //     id: 3,
      //     title: 'Inception',
      //     year: 2010,
      //     genre: 'Ciencia Ficción'
      //   }
      // ]//peliculas
    }
  },//data


methods: {
  
  seleccionarPelicula(pelicula){
    this.peliculaSeleccionada = pelicula;
    console.log('Peliculita Seleccionada', this.peliculaSeleccionada);
  },


  cerrarModal() {
    this.peliculaSeleccionada = null;
  },

  // agregarFavorito(pelicula) {
  //   const existe = this.favoritos.find(fav => fav.id === pelicula.id);

  //   if(!existe) {
  //     this.favoritos.push(pelicula);
  //     this.guardarFavoritos();
  //   }

    
  // },//agregarFavorito


  toggleFavorito(pelicula) {
      const existe = this.favoritos.find(f => f.id === pelicula.id);

      if(existe){
        this.favoritos = this.favoritos.filter(f => f.id !== pelicula.id);
      } else {
        this.favoritos.push(pelicula);
      }

      this.guardarFavoritos();

  },//toggleFavorite



  esFavorito(pelicula){
    return this.favoritos.some(f => f.id === pelicula.id);
  },


  guardarFavoritos(){
    localStorage.setItem('favoritos', JSON.stringify(this.favoritos))
    }//guardarFavoritos

  },//methods

computed:{
  peliculasFiltradas() {
    return this.peliculas.filter(pelicula =>
    pelicula.title 
      .toLowerCase()
      .includes(this.busqueda.toLowerCase())
    )



    
  },//peliculasFiltradas

  generosUnicos() {
    const generos = [];
    // console.log('generos unicos', this.peliculas.length)

    for(let pelicula of this.peliculas) {
      console.log(
    pelicula.title,
    pelicula.genre_ids
  );
    }


    // for(let i=0; i <this.peliculas.length; i++){
    //   const gen = this.peliculas[i].genre_ids;

    //   if(!generos.includes(gen)){
    //     generos.push(gen)
    //   }
    // }//for

    console.log('Generos: ',generos);
    return generos;


  }, // generosUnicos
 

peliculasGenFiltradas(){
  if(this.genero === "todos"){
    return this.peliculasFiltradas;
  }
      console.log(this.peliculasFiltradas.filter(pelicula => pelicula.genre_ids.includes(this.genero)));

      return this.peliculasFiltradas.filter(pelicula =>
    pelicula.genre_ids.includes(this.genero));


    }//peliculasFiltradas
  
},//computed


async mounted() {

  const response = await fetch(
    'https://api.themoviedb.org/3/movie/popular?language=es-ES',
    {
      headers:{
        Authorization: `Bearer ${process.env.VUE_APP_TMDB_TOKEN}`

      }
    }
  );

  const data = await response.json();
  console.log('La data bien piola: ', data);

  this.peliculas = data.results;


// Traer Géneros
const responseGeneros = await fetch(
     'https://api.themoviedb.org/3/genre/movie/list?language=es-ES',

    {
      headers: {
        Authorization: `Bearer ${process.env.VUE_APP_TMDB_TOKEN}`

      }
    }


);//responseGeneros

const dataGeneros = await responseGeneros.json();

this.generos = dataGeneros.genres

console.log('Generines', this.generos);
///Local Storage favoritos

const guardados = localStorage.getItem('favoritos');

  if(guardados) {
    this.favoritos = JSON.parse(guardados);
  }

}//async mounted


}
</script>

<style>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>



<template>
  
    <div>
        <h1>Peliculas</h1>
        
      <div class="filtros">
        <!-- <div v-for="pelicula in peliculas" :key="pelicula.id">
          <h3>{{ pelicula.title }}</h3>
          <p>{{ pelicula.year }}</p>
        </div> -->

        <!-- <select v-model="genero">
          <option value="todos">TODOS</option>
          <option v-for="gen in generosUnicos" :key="gen" :value="gen">
            {{ gen.toUpperCase() }}
          </option>
        
        </select> -->
        <select v-model="genero">
          <option value="todos">TODOS</option>
          <option v-for="gen in generos" :key="gen.id" :value="gen.id">
            {{ gen.name }}
          </option>
      </select>

        <input type="text"
          v-model="busqueda"
          placeholder="Buscar pelicula..."
        />

        <p>Buscar: {{ busqueda }}</p>
 {{console.log('filtro',peliculasFiltradas)}}
 {{console.log('filtroGen',peliculasGenFiltradas)}}

        <!-- <MovieCard 
            v-for="pelicula in peliculas"
            :key="pelicula.id"
            :pelicula="pelicula"
        /> -->
      
      </div>

        <div class="peliculas-container">
            <MovieCard 
                            v-for="pelicula in peliculasGenFiltradas"
                            :key="pelicula.id"
                            :pelicula="pelicula"
                            @ver-detalles="seleccionarPelicula"
                        />

        </div>
      
        </div>




      <div v-if="peliculaSeleccionada" class="modal-overlay" @click="cerrarModal">
  
  <div class="modal-content" @click.stop>

    <button class="close-btn" @click="cerrarModal">
      ✖
    </button>

    <h2>{{ peliculaSeleccionada.title }}</h2>

    <img
      :src="'https://image.tmdb.org/t/p/w500' + peliculaSeleccionada.poster_path"
      :alt="peliculaSeleccionada.title"
    >

    <p>{{ peliculaSeleccionada.overview }}</p>

    <p>⭐ {{ peliculaSeleccionada.vote_average }}</p>


     <!-- <button @click="agregarFavorito(peliculaSeleccionada)">
  ⭐ Agregar a favoritos
  </button> -->

        <button @click="toggleFavorito(peliculaSeleccionada)">
              
              {{ esFavorito(peliculaSeleccionada)
                ? '💔 Quitar de favoritos'
                : '⭐ Agregar a favoritos'
              }}

        </button>
  
  
  </div>

 

</div><!--v-if peliculaSeleccionada--->

<h2>⭐ Favoritos</h2>

<div v-if="favoritos.length === 0">
  No hay favoritos todavía
</div>

<div v-else>
  <div v-for="fav in favoritos" :key="fav.id">
    {{ fav.title }}
  </div>
</div>

</template>