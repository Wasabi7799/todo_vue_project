<script setup lang="ts">
import { ref } from 'vue'
import { Checkbox } from '@/Components/ui/checkbox'

//Define Data
const newTask = ref('')
const todos = ref([
  { id: 1, text: 'Learn Vue', completed: false},
  { id: 2, text: 'Install Shadcn UI', completed: false}
])

//Define Nethods
const addTodo = () => {
  if(newTask.value.trim() === '') return
  todos.value.push({
    id: Date.now(),
    text: newTask.value,
    completed: false
  })
  newTask.value = ''
}
</script>

<template>
  <div>
    <h1> My TODO list </h1>

    <div>
      <input v-model="newTask" placeholder="Write down todos" />
      <button @click="addTodo">Add TODO</button>
    </div>

    <u1>
      <li v-for="todo in todos" :key="todo.id">
        <!-- <input type="checkbox" v-model="todo.completed" /> -->
        <Checkbox
          :id="todo.id"
          :checked="todo.completed"
          @update.checked="(val: any) => todo.completed = val"
        />
        <span :class="{ 'done': todo.completed}">{{ todo.text }}</span>
      </li>
    </u1>
  </div>
</template>

<style scoped>
.done {
  text-decoration: line-through;
  color: gray;
}
</style>
