<script setup>
import Page from './components/icons/Page.vue'
import Header from './components/icons/Header.vue'
import Footer from './components/Footer.vue';
</script>


<template>
    <!-- W headerze znajdzie się nagłówek który przenosi do konkretnego segmentu strony (Bazowane na SPA) -->
     <!-- W Page znajdzie się główna zawartość strony-->
      <!-- W Footer znajdzie się stopka strony z ewentualnymi danymi kontaktowymi np. adres, telefon, email -->
    <Header />
  <Page />
  <Footer />
</template>