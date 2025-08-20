<!-- <script setup lang="ts">
import { ref, computed } from 'vue';

const x = ref(10);
const y=computed(()=>
  x.value*2
);

function add(amount: number) {
  x.value += amount;
}
function ops(amount: number) {
  x.value -= amount;
}

</script>

<template>
  <div>
    <p>{{ x }}</p>

    <p>{{ y }}</p>
    <button @click="add(1)">הכפל פי2</button>
    <button @click="ops(1)">הפחת 1</button>
    </div>
</template>


<style>

</style> -->


<script setup lang="ts">
import TaskManager from './views/TaskManager.vue';



</script>

<template>
<v-app>
    <TaskManager />
</v-app>
  <v-btn color="primary">בדיקה</v-btn>

</template>