<!-- App.vue -->
<template>
  <div id="app">
    <div class="container">
      <div class="header">
        <h1>Todo-list</h1>
        <div class="time-display">
          {{ currentTime }}
        </div>
      </div>

      <div class="content">
        <div class="input-group">
          <input
              type="text"
              v-model="newTask"
              placeholder="Yangi vazifa qo'shing..."
              @keyup.enter="addTask"
          >
          <button
              @click="addTask"
              :disabled="!newTask.trim()"
          >Qo'shish</button>
        </div>

        <ul class="task-list" v-if="tasks.length">
          <li class="task-item" v-for="(task, index) in tasks" :key="index">
            <span class="task-text">{{ task }}</span>
            <button class="delete-btn" @click="removeTask(index)">O'chirish</button>
          </li>
        </ul>

        <div class="empty-state" v-else>
          Hozircha vazifalar mavjud emas. Yangi vazifa qo'shing!
        </div>

        <div class="task-count" v-if="tasks.length">
          Jami vazifalar: {{ tasks.length }} ta
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'App',
  data() {
    return {
      newTask: '',
      tasks: [
        'I will wake up at 8 in the morning',
        'I will practice html for 1 hour',
        'I will give time for 2 hours css'
      ],
      currentTime: ''
    }
  },
  methods: {
    addTask() {
      if (this.newTask.trim()) {
        // Vazifani ro'yxatning boshiga qo'shamiz
        this.tasks.unshift(this.newTask.trim());
        // Inputni bo'shatamiz
        this.newTask = '';
      }
    },
    removeTask(index) {
      // Berilgan indeksdagi vazifani o'chiramiz
      this.tasks.splice(index, 1);
    },
    updateTime() {
      const now = new Date();
      const options = {
        weekday: 'long',
        year: 'numeric',
        month: 'long',
        day: 'numeric',
        hour: '2-digit',
        minute: '2-digit',
        second: '2-digit'
      };
      this.currentTime = now.toLocaleDateString('uz-UZ', options);
    }
  },
  mounted() {
    // Joriy vaqtni ko'rsatish
    this.updateTime();
    setInterval(this.updateTime, 1000);
  }
}
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}
body {
  background: linear-gradient(135deg, #6a11cb 0%, #2575fc 100%);
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: center;
  padding: 20px;
}
.container {
  width: 100%;
  max-width: 500px;
  background-color: white;
  border-radius: 15px;
  box-shadow: 0 10px 30px rgba(0, 0, 0, 0.2);
  overflow: hidden;
}
.header {
  background: linear-gradient(90deg, #3498db, #2980b9);
  color: white;
  padding: 25px;
  text-align: center;
}
h1 {
  font-size: 28px;
  margin-bottom: 10px;
}
.time-display {
  font-size: 16px;
  opacity: 0.9;
}
.content {
  padding: 25px;
}
.input-group {
  display: flex;
  margin-bottom: 25px;
  border-radius: 8px;
  overflow: hidden;
  box-shadow: 0 3px 10px rgba(0, 0, 0, 0.1);
}
.input-group input {
  flex: 1;
  padding: 15px;
  border: none;
  font-size: 16px;
  outline: none;
  background: #f8f9fa;
}
.input-group button {
  padding: 15px 25px;
  background-color: #2ecc71;
  color: white;
  border: none;
  cursor: pointer;
  font-size: 16px;
  font-weight: bold;
  transition: background-color 0.3s;
}
.input-group button:hover {
  background-color: #27ae60;
}
.input-group button:disabled {
  background-color: #bdc3c7;
  cursor: not-allowed;
}
.task-list {
  list-style-type: none;
  max-height: 400px;
  overflow-y: auto;
}
.task-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 15px;
  background-color: #f8f9fa;
  border-radius: 8px;
  margin-bottom: 12px;
  animation: fadeIn 0.5s;
  transition: transform 0.2s, box-shadow 0.2s;
}
.task-item:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
}
.task-text {
  flex: 1;
  margin-right: 15px;
  word-break: break-word;
  font-size: 16px;
  color: #2c3e50;
}
.delete-btn {
  background-color: #e74c3c;
  color: white;
  border: none;
  border-radius: 6px;
  padding: 8px 15px;
  cursor: pointer;
  transition: background-color 0.3s;
  font-size: 14px;
}
.delete-btn:hover {
  background-color: #c0392b;
}
.empty-state {
  text-align: center;
  color: #7f8c8d;
  padding: 30px;
  font-style: italic;
}
.task-count {
  text-align: center;
  margin-top: 20px;
  color: #7f8c8d;
  font-size: 14px;
}
@keyframes fadeIn {
  from { opacity: 0; transform: translateY(-10px); }
  to { opacity: 1; transform: translateY(0); }
}
@media (max-width: 600px) {
  .container {
    margin: 10px;
  }
  .input-group {
    flex-direction: column;
  }
  .input-group input {
    width: 100%;
  }
  .input-group button {
    width: 100%;
    padding: 12px;
  }
}
</style>