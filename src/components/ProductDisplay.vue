<template>
  <div :class="['page-container', pageThemeClass]">
    <!-- SKELETON LOADER -->
    <div v-if="isLoading" class="card skeleton-card">
      <div class="skeleton-image"></div>
      <div class="skeleton-details">
        <div class="skeleton-line title"></div>
        <div class="skeleton-line category"></div>
        <div class="skeleton-line description"></div>
        <div class="skeleton-line description short"></div>
        <div class="skeleton-line price"></div>
        <div class="skeleton-buttons">
          <div class="skeleton-button"></div>
          <div class="skeleton-button"></div>
        </div>
      </div>
    </div>

    <!-- PRODUCT CARD -->
    <div v-else-if="product && isProductAvailable" class="card product-card">
      <div class="product-image-container">
        <img :src="product.image" alt="Product Image" class="product-image">
      </div>
      <div class="product-details">
        <h2 class="product-title">{{ product.title }}</h2>
        <div class="product-meta">
          <span class="product-category">{{ product.category }}</span>
          <div class="product-rating">
            <span>{{ product.rating.rate }}/5</span>
            <div class="rating-dots">
              <span v-for="i in 5" :key="i" :class="['dot', { filled: i <= Math.round(product.rating.rate) }]"></span>
            </div>
          </div>
        </div>
        <hr>
        <p class="product-description">{{ product.description }}</p>
        <hr>
        <span class="product-price">${{ product.price }}</span>
        <div class="buttons-container">
          <button class="btn buy-now">Buy now</button>
          <button @click="getNextProduct" class="btn next-product">Next product</button>
        </div>
      </div>
    </div>

    <!-- UNAVAILABLE CARD -->
    <div v-else class="card unavailable-card">
      <div class="sad-face"></div>
      <p>This product is unavailable to show</p>
      <button @click="getNextProduct" class="btn next-product">Next product</button>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, computed } from 'vue';

// --- State Management ---
const currentIndex = ref(1);
const product = ref(null);
const isLoading = ref(true);
const isProductAvailable = ref(false);
const maxProducts = 20;

// --- Fetch Product Data ---
const fetchProduct = async () => {
  isLoading.value = true;
  product.value = null;
  isProductAvailable.value = false;

  try {
    const response = await fetch(`https://fakestoreapi.com/products/${currentIndex.value}`);
    if (!response.ok) throw new Error("Failed to fetch");

    const productData = await response.json();
    const category = productData.category.toLowerCase();

    if (category === "men's clothing" || category === "women's clothing") {
      product.value = productData;
      isProductAvailable.value = true;
    } else {
      isProductAvailable.value = false;
    }
  } catch (error) {
    console.error("Error fetching product:", error);
    isProductAvailable.value = false;
  } finally {
    isLoading.value = false;
  }
};

// --- Next Product Button ---
const getNextProduct = () => {
  currentIndex.value = currentIndex.value < maxProducts ? currentIndex.value + 1 : 1;
  fetchProduct();
};

// --- Page Theme ---
const pageThemeClass = computed(() => {
  if (isLoading.value || !isProductAvailable.value) return 'unavailable-theme';
  if (product.value.category.toLowerCase() === "men's clothing") return 'men-theme';
  if (product.value.category.toLowerCase() === "women's clothing") return 'women-theme';
  return 'unavailable-theme';
});

// --- Lifecycle Hook ---
onMounted(() => {
  fetchProduct();
});
</script>

<style scoped>
/* --- Base Layout --- */
.page-container {
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  padding: 2rem;
  box-sizing: border-box;
  transition: background-color 0.4s ease;
}

.card {
  background-color: var(--white);
  border-radius: 10px;
  box-shadow: 0 4px 8px rgba(0,0,0,0.1);
  width: 100%;
  max-width: 850px;
}
hr {
  border: none;
  border-top: 1px solid var(--grey-light);
  margin: 1rem 0;
}

/* --- Product Card --- */
.product-card {
  display: flex;
  flex-wrap: wrap;
  padding: 3rem;
  gap: 3rem;
}
.product-image-container { flex: 1; min-width: 200px; }
.product-image { width: 100%; display: block; }
.product-details { flex: 1.5; min-width: 300px; display: flex; flex-direction: column; }
.product-title { font-size: 1.75rem; font-weight: 600; margin: 0; color: var(--black-light); }
.product-meta { display: flex; justify-content: space-between; align-items: center; color: #666; margin: 0.75rem 0; }
.product-category { text-transform: capitalize; }
.product-rating { display: flex; align-items: center; gap: 0.5rem; }
.rating-dots { display: flex; gap: 3px; }
.dot { width: 15px; height: 15px; border-radius: 50%; background-color: var(--grey); }
.dot.filled { background-color: var(--blue-dark); }
.product-description { flex-grow: 1; color: var(--black-light); line-height: 1.5; }
.product-price { font-size: 1.75rem; font-weight: 600; }
.men-theme .product-price { color: var(--blue-dark); }
.women-theme .product-price { color: var(--pink-dark); }

.buttons-container { display: flex; gap: 1rem; margin-top: 1rem; }
.btn {
  padding: 0.75rem 1.5rem;
  border-radius: 4px;
  border: 1px solid;
  cursor: pointer;
  font-weight: 600;
  transition: all 0.2s ease;
  font-size: 0.9rem;
}
.buy-now { color: var(--white); }
.men-theme .buy-now { background-color: var(--blue-dark); border-color: var(--blue-dark); }
.women-theme .buy-now { background-color: var(--pink-dark); border-color: var(--pink-dark); }
.next-product { background-color: var(--white); }
.men-theme .next-product { color: var(--blue-dark); border-color: var(--blue-dark); }
.women-theme .next-product { color: var(--pink-dark); border-color: var(--pink-dark); }
.unavailable-theme .next-product { color: var(--black-light); border-color: var(--black-light); }

/* --- Unavailable Card --- */
.unavailable-card {
  padding: 4rem;
  text-align: center;
  color: var(--black-light);
}
.sad-face {
  width: 100px;
  height: 50px;
  border: 5px solid var(--grey-light);
  border-bottom: 0;
  border-radius: 50px 50px 0 0;
  margin: 0 auto 1.5rem auto;
  position: relative;
  transform: rotate(180deg);
}
.sad-face::before, .sad-face::after {
  content: '';
  position: absolute;
  width: 10px;
  height: 10px;
  background: var(--grey-light);
  border-radius: 50%;
  top: 20px;
}
.sad-face::before { left: 25px; }
.sad-face::after { right: 25px; }
.unavailable-card p { font-size: 1.25rem; margin-bottom: 1.5rem; }

/* --- Skeleton Loader --- */
.skeleton-card { display: flex; padding: 3rem; gap: 3rem; }
.skeleton-image { flex: 1; background-color: var(--grey-light); border-radius: 8px; }
.skeleton-details { flex: 1.5; }
.skeleton-line { background-color: var(--grey-light); border-radius: 4px; margin-bottom: 1rem; }
.skeleton-line.title { height: 28px; width: 90%; }
.skeleton-line.category { height: 16px; width: 30%; }
.skeleton-line.description { height: 16px; width: 100%; }
.skeleton-line.description.short { width: 70%; }
.skeleton-line.price { height: 28px; width: 40%; margin-top: 2rem; }
.skeleton-buttons { display: flex; gap: 1rem; margin-top: 1.5rem; }
.skeleton-button { height: 45px; width: 120px; background-color: var(--grey-light); border-radius: 4px; }
.skeleton-card * { animation: pulse 1.5s cubic-bezier(0.4, 0, 0.6, 1) infinite; }

@keyframes pulse {
  0%, 100% { opacity: 1; }
  50% { opacity: 0.5; }
}
</style>
