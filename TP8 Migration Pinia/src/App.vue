<template>
  <h1>Gestionnaire de tâches</h1>
  <p class="loading" v-show="tasksStore.loading">Chargement...</p>

  <TaskForm />

  <div class="tabs">
    <button
      v-for="option in filtres"
      :key="option.value"
      :class="{ active: tasksStore.filtre === option.value }"
      @click="tasksStore.filtre = option.value"
    >
      {{ option.label }}
    </button>
  </div>

  <p>{{ tasksStore.nombreRestantes }} tâche(s) restante(s)</p>

  <TaskItem v-for="task in tasksStore.tachesTriees" :key="task.id" :task="task" />
</template>

<script setup>
import { onMounted } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskItem from './components/TaskItem.vue'
import { useTasksStore } from './stores/tasks'

const tasksStore = useTasksStore()
const filtres = [
  { value: 'toutes', label: 'Toutes' },
  { value: 'actives', label: 'Actives' },
  { value: 'terminees', label: 'Terminées' }
]

onMounted(() => {
  tasksStore.chargerTaches()
})
</script>
