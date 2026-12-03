<template>
  <form @submit.prevent="tasksStore.ajouterTache">
    <input v-model="tasksStore.newTask.title" placeholder="Nouvelle tâche" />
    <select v-model="tasksStore.newTask.priority">
      <option value="basse">Basse</option>
      <option value="moyenne">Moyenne</option>
      <option value="haute">Haute</option>
    </select>
    <button type="submit" :disabled="!tasksStore.formulaireValide">Ajouter</button>
  </form>
</template>

<script setup>
import { useTasksStore } from '../stores/tasks'

const tasksStore = useTasksStore()
</script>
