<script setup lang="ts">
import { ref } from 'vue';

 const task = ref({
   id: 0,
   title: '',
   description: '',
   completed: false
 });    


interface Task {
  id: number
  title: string
  description: string
  completed: boolean
}

const props = defineProps<{ task: Task }>()
const emit = defineEmits<{
  (e: 'update', task: { id: number, title: string, description: string, completed: boolean }): void
}>();           

</script>                   