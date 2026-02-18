<template>
  <div class="app">
    <!-- HEADER -->
    <header class="top">
      <h1>🌮 Cafeteria UPA </h1>
      <p>Usa tus puntos para obtener alimentos</p>
    </header>

    <!-- BUSCADOR -->
    <div class="filters">
      <input
        v-model="busqueda"
        placeholder="Buscar alimento..."
      />
    </div>

    <!-- GRID -->
    <section class="grid">
      <div
        v-for="p in filtrados"
        :key="p.id_producto"
        class="card"
      >
        <img :src="p.imagen" alt="producto" />

        <div class="info">
          <h3>{{ p.nombre }}</h3>
          <span class="categoria">{{ p.categoria }}</span>

          <div class="prices">
            <div class="money">💲{{ p.precio_real }}</div>
            <div class="points">⭐ {{ p.puntos }} pts</div>
          </div>
        </div>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from "vue";

const API = "https://script.googleusercontent.com/macros/echo?user_content_key=AehSKLiBNIWk3d2WAE3-0ihPlZJtIRJVRjEf7rLj4Wu5TNmvbXhsKeqGaiDHAPkRm5DkOXkCAft9PYdfnUvfQ6kY4q0MRMN7gDbIxEW49bOl7FxpLxo9AbJTcfMgsP-gzSbVIRmd6a8NilQmuwYloMjsEZ5qtvybTNSbrCxczRcXGDeq14QU9ZL0UzFko-pjv22mNX81bpURpSDdkM0EzZh7JJgK8WCZBiCu0Ch1vFgZyXgBP61_5GIs4XRssRsIP-VlBrzoxa7ZjOxjDkbjiOvyCCIRd4q71g&lib=MOmYJQtNlPD6mmGn173VaGEp7lTnrkX4I";

const productos = ref([]);
const busqueda = ref("");

const cargar = async () => {
  const res = await fetch(API);
  productos.value = await res.json();
};

const filtrados = computed(() =>
  productos.value.filter(p =>
    p.nombre.toLowerCase().includes(busqueda.value.toLowerCase())
  )
);

onMounted(cargar);
</script>

<style scoped>
/* CONTENEDOR GLOBAL */
.app {
  min-height: 100vh;
  width: 100%;
  background: linear-gradient(180deg, #f17b44, #020617);
  padding: 20px;
  font-family: "Segoe UI", sans-serif;
}

/* HEADER */
.top {
  text-align: center;
  color: white;
  margin-bottom: 25px;
}

.top h1 {
  font-size: 34px;
  margin-bottom: 5px;
}

.top p {
  color: #cbd5f5;
}

/* BUSCADOR */
.filters {
  display: flex;
  justify-content: center;
  margin-bottom: 30px;
  
}

.filters input {
  width: 100%;
  max-width: 40rem;
  padding: 12px 18px;
  border-radius: 2rem;
  background: white;
  outline: none;
  font-size: 14px;
  
}

/* GRID */
.grid {
  display: grid;
  gap: 24px;
  grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  justify-items: center;
}

/* CARD */
.card {
  width: 100%;
  max-width: 280px;
  background: #0f172a;
  border-radius: 22px;
  overflow: hidden;
  box-shadow: 0 12px 35px rgba(0, 0, 0, 0.6);
  transition: transform 0.25s ease;
}

.card:hover {
  transform: translateY(-6px);
}

.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;
}

/* INFO */
.info {
  padding: 16px;
  color: white;
}

.info h3 {
  margin: 0;
  font-size: 18px;
}

.categoria {
  font-size: 12px;
  color: #94a3b8;
}

/* PRECIOS */
.prices {
  display: flex;
  justify-content: space-between;
  margin: 14px 0;
}

.money {
  color: #22c55e;
  font-weight: bold;
}

.points {
  color: #facc15;
  font-weight: bold;
}

/* BOTÓN */
.btn {
  width: 100%;
  padding: 10px;
  border-radius: 20px;
  border: none;
  background: linear-gradient(45deg, #f97316, #fb923c);
  color: white;
  font-weight: bold;
  cursor: pointer;
}

.btn:hover {
  opacity: 0.9;
}

/* RESPONSIVE */
@media (max-width: 480px) {
  .top h1 {
    font-size: 26px;
  }

  .card img {
    height: 160px;
  }
}
</style>
