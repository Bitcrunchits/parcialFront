<script setup lang="ts">
import { RouterLink, RouterView } from 'vue-router'

</script>

<template>
  <header>
    <div class="text-5xl">parcial de frontend</div>
    <div class="wrapper">


      <nav>
        <RouterLink to="/">Home</RouterLink>

      </nav>
    </div>
  </header>

  <RouterView />
</template>



<style scoped></style>
