<script setup lang="ts">
import { ref, computed } from 'vue';
interface Task {
  id: number
  title: string
  completed: boolean
}

const props = defineProps<{
  task: Task
}>()

const emit = defineEmits<{
  (e: 'Done', id: number): void
  (e: 'delete', id: number): void
  (e: 'update', UpdateTask: Task): void
}>()



</script>

<template>
  <tr>
    <td>
      <span :style="{ textDecoration: task.completed ? 'line-through' : 'none' }">
        {{ task.title }}
      </span>
    </td>
    <td>
      <v-chip :color="task.completed ? 'green' : 'orange'" dark>
        {{ task.completed ? 'בוצע' : 'לא בוצע' }}
      </v-chip>
    </td>
    <td>
      <v-btn
        icon
        :color="task.completed ? 'success' : 'primary'"
        @click="emit('Done', task.id)"
        title="סמן כבוצע / לא בוצע"
      >
        <v-icon>mdi-check</v-icon>
      </v-btn>
      <v-btn
        icon
        color="error"
        @click="emit('delete', task.id)"
        title="מחק משימה"
      >
        <v-icon>mdi-delete</v-icon>
      </v-btn>
    </td>
  </tr>
</template>
