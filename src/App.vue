<template>
  <div>
    <input v-model="task" placeholder="enter" />
    <button @click="addTask">Add</button>

    <ul>
      <li v-for="t in tasks" :key="t.id">
        <span :style="{ textDecoration: t.done ? 'line-through' : 'none' }">
          {{ t.title }}
        </span>

        <button @click="toggleTask(t.id)">Done</button>
        <button @click="deleteTask(t.id)">Delete</button>
      </li>
    </ul>
  </div>
</template>

<script>
export default {
  data() {
    return {
      task: "",
      tasks: [],
    };
  },
  methods: {
    addTask() {
      if (!this.task) return;

      this.tasks.push({
        id: Date.now(),
        title: this.task,
        done: false,
      });

      this.task = "";
    },

    toggleTask(id) {
      this.tasks = this.tasks.map((t) =>
        t.id === id ? { ...t, done: !t.done } : t,
      );
    },

    deleteTask(id) {
      this.tasks = this.tasks.filter((t) => t.id !== id);
    },
  },
};
</script>
