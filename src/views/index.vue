<template>
  <v-container fluid class="eco-bg pa-6">

    <!-- HEADER -->
    <v-row class="mb-6" align="center" justify="space-between">
      <div>
        <h1 class="title">🌱 EcoPuntos</h1>
        <p class="subtitle">Sistema Escolar de Recompensas por Reciclaje</p>
      </div>
      <v-chip color="green" variant="flat" class="px-4 py-2">
        ♻ Escuela Sustentable
      </v-chip>
    </v-row>

    <!-- TARJETAS DE MÉTRICAS -->
    <v-row dense class="mb-6">
      <v-col cols="12" md="3" v-for="card in stats" :key="card.title">
        <v-card class="stat-card" elevation="6">
          <v-card-title class="text-green">{{ card.title }}</v-card-title>
          <v-card-text class="stat-value">{{ card.value }}</v-card-text>
        </v-card>
      </v-col>
    </v-row>

    <!-- TABLA DE ALUMNOS -->
    <v-card elevation="6" class="pa-4 table-card">
      <v-card-title class="text-h6 text-green">Ranking de EcoPuntos</v-card-title>

      <v-data-table
        :headers="headers"
        :items="alumnos"
        item-key="nombre"
        class="elevation-1"
      >
        <template #item.puntos="{ item }">
          <span class="points">{{ item.puntos }}</span>
        </template>

        <template #item.actions="{ index }">
          <v-btn color="green" size="small" @click="canjear(index)">
            Canjear
          </v-btn>
        </template>
      </v-data-table>
    </v-card>

  </v-container>
</template>

<script setup>
import { ref, onMounted } from "vue"

const API = "https://script.googleusercontent.com/macros/echo?user_content_key=AehSKLg6xZGuZpEsO4SQ4xEo9y0SmRSyZ0XhRns0PDItl2L6PiwvgkucH0kEn5NXGU6okhCnaHQuc02bZhTvZD6RCcloIeVJk8d16cMho0AC5BmWapsY-qy1vdDS6WoJ9b6ISOn0d71fhaMqHMb48Mz9EsyVW1J_uiFHCSpx6Pye4u_YjrEr9p77rgaKpca3jFzRqlGrVhw3eM7EuqZP8Mneox_5sa08dntbzQylIsAD5jJHr6gtvnG6HzNtwwYqSwiA8O9iOlYPI2gS5DjCrNL66huW6JYzajkPbsNFit5F&lib=M7ww96Pmidcct-qCta98N6d-XiN7d5_XA"
const alumnos = ref([])

const headers = [
  { title: "Alumno", key: "nombre" },
  { title: "Grupo", key: "grupo" },
  { title: "Material", key: "material" },
  { title: "Puntos", key: "puntos" },
  { title: "Acción", key: "actions", sortable: false },
]

const stats = ref([
  { title: "Material Reciclado", value: "128 Kg" },
  { title: "Puntos Hoy", value: "2,450" },
  { title: "Alumnos Participando", value: "0" },
  { title: "Premios Canjeados", value: "34" },
])

/* Cargar datos reales */
async function cargarAlumnos() {
  const res = await fetch(API)
  const data = await res.json()
  alumnos.value = data
  stats.value[2].value = data.length
}

onMounted(cargarAlumnos)

/* CANJE REAL */
async function canjear(index) {
  const alumno = alumnos.value[index]

  const res = await fetch(API, {
    method: "POST",
    body: JSON.stringify({ id: alumno.id }),
  })

  const data = await res.json()

  alert(data.msg)

  if (data.ok) cargarAlumnos()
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
}

.subtitle {
  opacity: 0.7;
}

.stat-card {
  background: #162a32;
  border-radius: 14px;
}

.stat-value {
  font-size: 26px;
  font-weight: bold;
  color: white;
}

.table-card {
  background: #162a32;
  border-radius: 14px;
}

.points {
  color: #4caf50;
  font-weight: bold;
}
</style>
