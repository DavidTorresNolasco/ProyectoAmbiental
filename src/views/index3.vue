<template>
  <div class="shop-container">
    <!-- HEADER -->
    <header class="shop-header">
      <h1>Sistema de Puntos</h1>
      <p>Gestión de clientes y recompensas</p>
    </header>

    <!-- FORMULARIO -->
    <section class="create-card">
      <input v-model="formNuevo.id_usuario" placeholder="ID Usuario" />
      <input v-model="formNuevo.nombre" placeholder="Nombre" />
      <input v-model.number="formNuevo.puntos" type="number" placeholder="Puntos" />
      <button class="btn-primary" @click="crearUsuario">Agregar</button>
    </section>

    <!-- GRID TIPO TIENDA -->
    <section class="grid">
      <div class="card" v-for="u in usuarios" :key="u.id_usuario">
        <div class="card-img">
          🪪
        </div>

        <h3>{{ u.nombre }}</h3>
        <p class="user-id">ID: {{ u.id_usuario }}</p>

        <div class="points">
          ⭐ {{ u.puntos }} pts
        </div>

        <div class="card-actions">
          <button class="btn-edit" @click="abrirEditar(u)">Editar</button>
          <button class="btn-delete" @click="eliminar(u.id_usuario)">Eliminar</button>
        </div>
      </div>
    </section>

    <!-- MODAL -->
    <div v-if="mostrarModal" class="modal-overlay">
      <div class="modal">
        <h3>Editar puntos</h3>

        <p><b>{{ formEditar.nombre }}</b></p>

        <input v-model.number="formEditar.puntos" type="number" />

        <div class="acciones">
          <button class="btn-primary" @click="actualizarPuntos">Guardar</button>
          <button class="btn-cancel" @click="cerrarModal">Cancelar</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted } from "vue";

const API = "https://script.google.com/macros/s/AKfycbxUBVWd7UhH8v8yZrYhvIgESP0IX7AcC2Wk5Qx5WRcog2st7rPnEmfVVZfTHXJfj0Hb/exec";

const usuarios = ref([]);

const formNuevo = ref({
  id_usuario: "",
  nombre: "",
  puntos: 0
});

const formEditar = ref({});
const mostrarModal = ref(false);

// 📥 Cargar datos
const cargar = async () => {
  const res = await fetch(API);
  usuarios.value = await res.json();
};

// ➕ Crear usuario
const crearUsuario = async () => {
  if (!formNuevo.value.id_usuario || !formNuevo.value.nombre) {
    alert("Completa los datos");
    return;
  }

  // Evitar duplicados en frontend
  if (usuarios.value.some(u => u.id_usuario == formNuevo.value.id_usuario)) {
    alert("Ese ID ya existe, se actualizará.");
  }

  await fetch(API, {
    method: "POST",
    body: JSON.stringify({
      action: "create",
      ...formNuevo.value
    }),
  });

  formNuevo.value = { id_usuario: "", nombre: "", puntos: 0 };
  cargar();
};

// ✏️ Abrir modal editar
const abrirEditar = (u) => {
  formEditar.value = { ...u };
  mostrarModal.value = true;
};

// 💾 Actualizar puntos
const actualizarPuntos = async () => {
  await fetch(API, {
    method: "POST",
    body: JSON.stringify({
      action: "update",
      ...formEditar.value
    }),
  });

  mostrarModal.value = false;
  cargar();
};

// ❌ Eliminar
const eliminar = async (id) => {
  await fetch(API, {
    method: "POST",
    body: JSON.stringify({
      action: "delete",
      id_usuario: id
    }),
  });
  cargar();
};

const cerrarModal = () => {
  mostrarModal.value = false;
};

onMounted(cargar);
</script>

<style scoped>
body {
  background: #f5f6f8;
}

/* CONTENEDOR */
.shop-container {
  max-width: 1200px;
  margin: auto;
  font-family: Arial, sans-serif;
  padding: 20px;
}

/* HEADER */
.shop-header {
  text-align: center;
  margin-bottom: 30px;
}

.shop-header h1 {
  margin: 0;
  font-size: 32px;
}

.shop-header p {
  color: #777;
}

/* FORM CREAR */
.create-card {
  display: flex;
  gap: 10px;
  margin-bottom: 30px;
  background: white;
  padding: 15px;
  border-radius: 8px;
}

.create-card input {
  flex: 1;
  padding: 8px;
}

/* GRID */
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
}

/* CARD */
.card {
  background: white;
  border-radius: 10px;
  padding: 15px;
  text-align: center;
  box-shadow: 0 4px 10px rgba(0,0,0,0.08);
  transition: transform .2s;
}

.card:hover {
  transform: translateY(-5px);
}

.card-img {
  font-size: 50px;
  margin-bottom: 10px;
}

.card h3 {
  margin: 5px 0;
}

.user-id {
  color: #777;
  font-size: 13px;
}

/* PUNTOS */
.points {
  font-size: 20px;
  font-weight: bold;
  color: #2e7d32;
  margin: 10px 0;
}

/* BOTONES */
.card-actions {
  display: flex;
  justify-content: space-between;
  gap: 10px;
}

button {
  cursor: pointer;
  border: none;
  padding: 8px 10px;
  border-radius: 5px;
}

.btn-primary {
  background: #2e7d32;
  color: white;
}

.btn-edit {
  background: #1976d2;
  color: white;
  flex: 1;
}

.btn-delete {
  background: #d32f2f;
  color: white;
  flex: 1;
}

.btn-cancel {
  background: #9e9e9e;
  color: white;
}

/* MODAL */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,.6);
  display: flex;
  justify-content: center;
  align-items: center;
}

.modal {
  background: white;
  padding: 20px;
  border-radius: 10px;
  width: 280px;
  text-align: center;
}

.modal input {
  width: 100%;
  padding: 8px;
  margin-top: 10px;
}

.acciones {
  display: flex;
  gap: 10px;
  margin-top: 15px;
}
</style>