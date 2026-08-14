<script>
export default {
  data() {
    return {
      status: true,
      tasks: [
        { id: 1, title: "Do the dishes" },
        { id: 2, title: "Take out the trash" },
        { id: 3, title: "Mow the lawn" },
      ],
    };
  },
  methods: {
    toogleStatus() {
      this.status = !this.status;
    },
  },
};
</script>

<template>
  <div id="appDiv">
    <h1>Vue Jobs</h1>
    <p v-if="status">User is active</p>
    <p v-else>User is inactive</p>
    <ul>
      <li v-for="task in tasks" :key="task.id">{{ task.title }}</li>
    </ul>
    <button @click="toogleStatus">Toggle Status</button>
  </div>
</template>
