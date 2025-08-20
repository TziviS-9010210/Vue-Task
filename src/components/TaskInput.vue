<script setup lang="ts">
import { ref, computed } from 'vue';


const newTask=ref('');

const emit = defineEmits<{
  (e: 'add-task', task: { title: string }): void;
}>();
const submitTask = () => {
    const trimmedTask = newTask.value.trim();
    if (trimmedTask) {
        emit('add-task', { title: trimmedTask });
        newTask.value = '';
    }
}
  

</script>

<template>
<v-row>
    <v-col>
        <v-text-field v-model="newTask" @keyup.enter="submitTask" placeholder="הוסף משימה חדשה" />
    </v-col>
    <v-col>
        <v-btn @click="submitTask">הוספת משימה</v-btn>
    </v-col>
</v-row>
</template>

