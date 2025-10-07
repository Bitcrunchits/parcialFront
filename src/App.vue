<script setup lang="ts">
import { list } from 'postcss';
import { RouterLink, RouterView } from 'vue-router'


const arrayPrendas = [{ 
  id: 1, 
  nombre: 'Camisa Clásica', 
  talle: 'M', 
  color: 'Azul', 
  precio: 50.99, 
  stock: 12 },
  
   { id: 2, 
    nombre: 'Pantalón Cargo', 
    talle: 'L', 
    color: 'Verde', precio: 89.50, stock: 4 }, { id: 3, nombre: 'Vestido Veraniego', talle: 'S', color: 'Rojo', precio: 35.00, stock: 0 }, { id: 4, nombre: 'Chaqueta Denim', talle: 'XL', color: 'Azul', precio: 120.00, stock: 15 }, { id: 5, nombre: 'Jersey de Lana', talle: 'M', color: 'Gris', precio: 65.75, stock: 6 }, { id: 6, nombre: 'Short Deportivo', talle: 'S', color: 'Negro', precio: 25.00, stock: 2 }, { id: 7, nombre: 'Falda Plisada', talle: 'L', color: 'Negro', precio: 45.00, stock: 0 },
];


 
</script>


<template>
  <header>
    <div class="text-5xl">parcial de frontend</div>
    <div class="wrapper">
     <nav>
        <ul class="sm-flex-col flex-row ">
          <li v-for="(lista, id) in arrayPrendas" :key="id"> cod: {{ lista.id }} Producto:{{ lista.nombre }} Color:  {{ lista.color }}Precio:  {{ lista.precio }} Stock:  {{ lista.stock }}</li>

        </ul>
     </nav>
     <body>

      <div>

      </div>


     </body>
    </div>
  </header>

  <RouterView />
</template>



<style scoped>
.colorRed {
  color: red;
}

.colorYellow {
  color: yellow
}

colorGreen {
  color: green
}
</style> 
