<script setup>
import { onMounted, ref } from "vue";

// export default {
// setup() {
// NON-REACTIVE STATE
// const name = "John Doe";
// const status = false;
// const tasks = [
//   { id: 1, title: "Do the dishes" },
//   { id: 2, title: "Take out the trash" },
//   { id: 3, title: "Mow the lawn" },
// ];

// REACTIVE STATE VALUES
const name = ref("John Doe");
const status = ref(false);
const newTask = ref("");
const tasks = ref([
  { id: 1, title: "Do the dishes" },
  { id: 2, title: "Take out the trash" },
  { id: 3, title: "Mow the lawn" },
]);

function toogleStatus() {
  status.value = !status.value;
}

const addTask = () => {
  // console.log(newTask.value);
  tasks.value.push({
    id: tasks.value.length + 1,
    title: newTask.value,
  });
  newTask.value = "";
  // console.log(tasks.value);
};

const removeTask = (id) => {
  tasks.value = tasks.value.filter((task) => task.id !== id);
};

onMounted(async () => {
  const res = await fetch("https://jsonplaceholder.typicode.com/todos");
  const data = await res.json();
  tasks.value = data.map((task, i) => {
    return {
      id: i + 1,
      title: task.title,
    };
  });
});

// return { name, status, tasks, toogleStatus };
//   },
// };
</script>

<template>
  <div id="appDiv">
    <h1>{{ name }}</h1>
    <p v-if="status">User is active</p>
    <p v-else>User is inactive</p>
    <form @submit.prevent="addTask">
      <label for="name">Enter task</label>
      <input type="text" id="newTask" v-model="newTask" />
      <!-- // v-model -->
      <button type="submit">Add</button>
    </form>
    <ul>
      <li v-for="(task, i) in tasks" :key="task.id">
        <span>
          {{ task.title }}
        </span>
        <button @click="removeTask(task.id)">-</button>
        <!-- // @click="removeTask(...)" -->
      </li>
    </ul>
    <button @click="toogleStatus">Toggle Status</button>
  </div>
</template>
