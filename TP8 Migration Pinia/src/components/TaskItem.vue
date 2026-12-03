<template>
  <div class="task" :class="{ done: task.done }">
    <input type="checkbox" :checked="task.done" @change="tasksStore.basculerTache(task)" />
    <span class="task-title">{{ task.title }}</span>
    <span class="priority" :class="'priority-' + task.priority">{{ task.priority }}</span>
    <button class="btn-delete" @click="tasksStore.supprimerTache(task)">Supprimer</button>
  </div>
</template>

<script setup>
import { useTasksStore } from '../stores/tasks'

const props = defineProps({
  task: {
    type: Object,
    required: true
  }
})

const tasksStore = useTasksStore()
</script>
