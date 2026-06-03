<template>
  <div class="container d-flex justify-content-center align-items-center">
    <div class="card mt-3 col-7">
      <div class="card-body">

        <h1 class="text-center">Список завдань</h1>

        <input
          v-model="newTask"
          @keyup.enter="addTask"
          class="form-control mt-3"
          placeholder="Введіть завдання"
        />

        <button
          class="btn btn-primary mt-2"
          @click="addTask"
        >
          Додати
        </button>

        <div v-for="(task, index) in tasks" :key="index" class="mt-3">
          <input type="checkbox" v-model="task.done" />
          <span :style="{ textDecoration: task.done ? 'line-through' : '' }">
            {{ task.text }}
          </span>

          <button class="btn btn-danger btn-sm ms-2" @click="deleteTask(index)">
            Видалити
          </button>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: "App",
  data() {
    return {
      newTask: "",
      tasks: []
    };
  },
  methods: {
    addTask() {
      if (this.newTask.trim() === "") return;

      this.tasks.push({
        text: this.newTask,
        done: false
      });

      this.newTask = "";
    },

    deleteTask(index) {
      this.tasks.splice(index, 1);
    }
  }
};
</script>

<style>
body {
  background: silver;
  font-family: Arial;
}
</style>