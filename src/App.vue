<script setup>
import { ref, onMounted, watch } from 'vue'
const nuevaTarea = ref('')
const tareas = ref([])

onMounted(() => {
  const stored = localStorage.getItem('tareas')
  if (stored) {
    tareas.value = JSON.parse(stored)
  }
})
watch(tareas, (newTareas) => {
  localStorage.setItem('tareas', JSON.stringify(newTareas))
}, { deep: true })

function agregarTarea() {
if (nuevaTarea.value.trim() === '') return
tareas.value.push({ id: Date.now(), texto: nuevaTarea.value })
nuevaTarea.value = ''
}
function eliminarTarea(id) {
tareas.value = tareas.value.filter(tarea => tarea.id !== id)
}
</script>
<template>
<h1>Mi Lista de Tareas</h1>
<input v-model="nuevaTarea" @keyup.enter="agregarTarea"
placeholder="Añadir nueva tarea">
<button @click="agregarTarea">Agregar</button>
<ul>
  <li v-for="tarea in tareas" :key="tarea.id">
    {{ tarea.texto }}
    <button class="delete-btn" @click="eliminarTarea(tarea.id)">X</button>
  </li>
</ul>
</template>
<style scoped>
body {
  font-family: Arial, sans-serif;
  background-color: #f5f5f5;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
}
h1 {
  text-align: center;
  margin-bottom: 20px;
}
input, button {
  display: block;
  margin: 0 auto 20px;
  padding: 10px;
  border: 1px solid #ccc;
  border-radius: 4px;
}
ul {
  list-style: none;
  padding: 0;
  margin: 0;
  width: 100%;
  max-width: 600px;
}
li {
  width: 500px;
  margin: 10px auto;
  padding: 10px;
  border: 1px solid #ddd;
  border-radius: 4px;
  background-color: #fff;
  text-align: center;
}
.delete-btn {
  background: #f00;
  border: none;
  border-radius: 50%;
  width: 20px;
  height: 20px;
  cursor: pointer;
  font-size: 14px;
  color: white;
  margin-left: 10px;
  text-align: center;
  line-height: 20px;
}
</style>