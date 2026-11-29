<script setup lang="ts">
import { css } from '../../../panda.config.ts' // dopasuj ścieżkę do swojego outdir

const boxStyle = css({
  bg: 'red.400',
  p: '4',
  borderRadius: 'md',
})
</script>

<template>
    <!-- W headerze znajdzie się nagłówek który przenosi do konkretnego segmentu strony (Bazowane na SPA) -->
  <header>
    <h1>My App</h1>
  </header>
</template>