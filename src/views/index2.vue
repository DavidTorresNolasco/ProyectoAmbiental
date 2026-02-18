<template>
  <v-app>

    <!-- SIDEBAR -->
    <v-navigation-drawer app width="250" color="#0c1a20" theme="dark">
      <v-list nav density="comfortable">
        <v-list-item class="mb-8">
          <v-list-item-title class="text-h6 text-green">
            🌱 EcoPuntos
          </v-list-item-title>
        </v-list-item>

        <v-list-item v-for="item in menu" :key="item.title" link>
          <template #prepend>
            <v-icon>{{ item.icon }}</v-icon>
          </template>
          <v-list-item-title>{{ item.title }}</v-list-item-title>
        </v-list-item>
      </v-list>
    </v-navigation-drawer>

    <!-- CONTENIDO -->
    <v-main class="eco-bg">
      <v-container fluid class="pa-8">

        <!-- HEADER -->
        <v-row align="center" justify="space-between" class="mb-8">
          <v-col cols="12" md="8">
            <h1 class="title">Sistema de Recompensas Ambientales</h1>
            <p class="subtitle">
              Registro automático de reciclaje con puntos canjeables
            </p>
          </v-col>

          <v-col cols="12" md="4" class="text-md-end">
            <v-chip size="large" color="green" variant="flat">
              ♻ Escuela Sustentable
            </v-chip>
          </v-col>
        </v-row>

        <!-- MÉTRICAS -->
        <v-row class="mb-8" dense>
          <v-col
            v-for="card in stats"
            :key="card.title"
            cols="12"
            sm="6"
            md="3"
           
          >
            <v-card class="stat-card pa-4" elevation="6">
              <div class="stat-title">{{ card.title }}</div>
              <div class="stat-value">{{ card.value }}</div>
            </v-card>
          </v-col>
        </v-row>

        <!-- TABLA -->
        <v-card class="table-card pa-6" elevation="6">
          <v-card-title class="text-h6 letra mb-4">
            Ranking de EcoPuntos
          </v-card-title>

          <v-data-table
            :headers="headers"
            :items="alumnos"
            item-key="nombre"
            density="comfortable"
            class="table-style"
          >
            <template #item.puntos="{ item }">
              <span class="points">{{ item.puntos }}</span>
            </template>

            <template #item.actions="{ index }">
              <v-btn color="green" variant="flat" size="small" @click="canjear(index)">
                Canjear
              </v-btn>
            </template>
          </v-data-table>
        </v-card>

      </v-container>
    </v-main>

  </v-app>
</template>

<script setup>
import { ref } from "vue"

const menu = [
  { title: "Dashboard", icon: "mdi-view-dashboard" },
  { title: "Alumnos", icon: "mdi-account-group" },
  { title: "Historial", icon: "mdi-history" },
  { title: "Canjes", icon: "mdi-gift" },
  { title: "Configuración", icon: "mdi-cog" },
]

const stats = ref([
  { title: "Material Reciclado", value: "128 Kg" },
  { title: "Puntos Hoy", value: "2,450" },
  { title: "Alumnos Participando", value: "76" },
  { title: "Premios Canjeados", value: "34" },
])

const headers = [
  { title: "Alumno", key: "nombre" },
  { title: "Grupo", key: "grupo" },
  { title: "Material", key: "material" },
  { title: "Puntos", key: "puntos" },
  { title: "Acción", key: "actions", sortable: false },
]

const alumnos = ref([
  { nombre: "Luis Hernández", grupo: "3A", material: "PET", puntos: 120 },
  { nombre: "Ana Torres", grupo: "2B", material: "Cartón", puntos: 95 },
  { nombre: "Carlos Méndez", grupo: "1C", material: "Latas", puntos: 140 },
  { nombre: "María López", grupo: "3A", material: "Papel", puntos: 110 },
])

function canjear(index) {
  if (alumnos.value[index].puntos >= 50) {
    alumnos.value[index].puntos -= 50
    alert("Canje exitoso 🎉")
  } else {
    alert("No tiene suficientes puntos")
  }
}
</script>

<style scoped>
.eco-bg {
  min-height: 100vh;
  background: linear-gradient(135deg, #0f2027, #203a43, #2c5364);
  color: white;
}

.title {
  font-size: 28px;
  font-weight: 600;
  margin-bottom: 6px;
}

.subtitle {
  opacity: 0.7;
}

.stat-card {
  background: #ceecf8ba;
  border-radius: 16px;
  text-align: center;
}

.stat-title {
  color: #121d12;
  font-size: 14px;
  margin-bottom: 8px;
}

.stat-value {
  font-size: 26px;
  font-weight: bold;
}

.table-card {
  background: #eaf9ff9c;
  border-radius: 16px;
}

.points {
  color: #16ff1e;
  font-weight: bold;
}

.table-style {
  background: transparent;
}
.letra{
    color: rgb(11, 16, 11);
}
</style>
