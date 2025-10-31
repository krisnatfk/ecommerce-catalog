<template>
  <ProductDisplay />
</template>

<script setup>
import ProductDisplay from './components/ProductDisplay.vue';
</script>

<style>
/* Reset CSS dasar untuk browser */
body {
  margin: 0;
  font-family: 'Inter', sans-serif;
}

/* Import font dari Google Fonts */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&display=swap');

/* --- Color Palette Variables --- */
:root {
  --blue-dark: #002772;
  --pink-light: #FDE2FF;
  --white: #FFFFFF;
  --pink-dark: #720060;
  --blue-light: #D6E6FF;
  --black-light: #3F3F3F;
  --grey: #DCDCDC;
  --grey-light: #EFEFEF;
}

/* --- Theme Classes (Global) --- */
.men-theme { background-color: var(--blue-light); }
.women-theme { background-color: var(--pink-light); }
.unavailable-theme { background-color: var(--grey); }
</style>
