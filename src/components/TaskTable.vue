<script setup lang="ts">
import TaskRow from './TaskRow.vue'

interface Task {
  id: number
  title: string
  completed: boolean
}

const props = defineProps<{
  tasks: Task[]
}>()

const emit = defineEmits<{
  (e: 'Done', id: number): void
  (e: 'delete', id: number): void
}>()

function handleDone(id: number) { 
  emit('Done', id)
}


function handleDelete(id: number) {
  emit('delete', id)
}
</script>

<template>
  <v-table class="mt-6">
    <thead>
      <tr>
        <th>תיאור</th>
        <th>סטטוס</th>
        <th>פעולות</th>
      </tr>
    </thead>
    <tbody>
      <TaskRow
        v-for="task in props.tasks"
        :key="task.id"
        :task="task"
        @done="handleDone"
        @delete="handleDelete"
      />
    </tbody>
  </v-table>
</template>
