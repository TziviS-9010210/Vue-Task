<!-- <script lang="ts" setup >
import { ref, computed } from 'vue';
import TaskInput from '../components/TaskInput.vue';    
import TaskTable from '../components/TaskTable.vue';

interface Task {
  id: number;
  title: string;
  completed: boolean;
  
}
const tasks=ref<Task[]>([]);

function handleAddTask(task: { title: string }){
    const newTask:Task={
        id: Date.now(),
        title: task.title,
        completed: false
    }
    tasks.value.push(newTask);
}

</script>

<template>
<v-container>
    <v-card class="pa-4">
       <h1>Task Manager</h1>
       <TaskInput @add-task="handleAddTask"/>
    </v-card>
</v-container>
</template> -->



<script setup lang="ts">
import { ref } from 'vue'
import TaskInput from '../components/TaskInput.vue'
import TaskTable from '../components/TaskTable.vue'

// טיפוס של משימה
interface Task {
  id: number
  title: string
  completed: boolean
}

// מערך המשימות
const tasks = ref<Task[]>([])

function handleAddTask(task: { title: string ;}) {
  const newTask: Task = {
    id: Date.now(),
    title: task.title,
    completed: false
  }
  tasks.value.push(newTask)
}

function handleDoneTask(id: number) {
  const task = tasks.value.find(t => t.id === id)
  if (task) {
    task.completed = !task.completed
  }
}

// מחיקת משימה
function handleDeleteTask(id: number) {
  tasks.value = tasks.value.filter(t => t.id !== id)
}
</script>

<template>
  <v-container>
    <v-card class="pa-4">
      <h1 class="text-h5 mb-4">ניהול משימות</h1>

      <!-- רכיב הוספת משימה -->
      <TaskInput @add-task="handleAddTask" />

      <!-- טבלת המשימות -->
      <TaskTable
        :tasks="tasks"
        @done="handleDoneTask"
        @delete="handleDeleteTask"
      />
    </v-card>
  </v-container>
</template>
