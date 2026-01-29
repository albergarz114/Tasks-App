<script setup>
import { ref, onMounted } from 'vue';

    const name = ref('John Doe');
    const status = ref('active');
    const tasks = ref(['Task One', 'Task Two', 'Task Three']);
    const newTask = ref('');
    const isDark = ref(false);
    const isGerman = ref(false);
    const isMuted = ref(false);

    const playSound = () => {
      if(isMuted.value) return;

      const audio = new Audio('/Button.mp3');
      audio.currentTime = 0;
      audio.play();
    }


    const toggleStatus = () => {
      if(status.value === 'active') {
        status.value = 'pending';
      } else if (status.value === 'pending') {
        status.value = 'inactive';
      } else {
        status.value = 'active';
      }
    };

    const addTask = () => {
      if(newTask.value.trim() !== '') {
        tasks.value.push(newTask.value);
        newTask.value = '';
        playSound();
      }
    };

    const deleteTask = (index) => {
      tasks.value.splice(index, 1);
      playSound();
    };

    onMounted(async () => {
      try {
        const response = await fetch('https://jsonplaceholder.typicode.com/todos');
        const data = await response.json();
        tasks.value = data.map((task) => task.title);
      } catch(error) {
        console.log('Error fetching tasks');
      }
    });

    const toggleTheme = () => {
      isDark.value = !isDark.value;
    }

    const toggleLanguage = () => {
      isGerman.value = !isGerman.value;
    }
    
</script>


<template>
  <div :class="{ 'dark-theme' : isDark }" class="app-container">

    <button class="theme-toggle" @click="toggleTheme">
      {{ isDark ? '☀️ Light Mode' : '🌙 Dark Mode' }}
    </button>

    <button class="theme-language" @click="toggleLanguage">
      {{ isGerman ? 'DE' : 'EN'}}
    </button>

    <button class="btn" @click="isMuted = !isMuted">
      {{ isMuted ? '🔇 Muted' : '🔊 Sound On'}}
    </button>

    <h1> {{name}}</h1>
 <p v-if="status === 'active'"> {{ isGerman ? "Benutzer ist aktiv" : "User is active"}} </p>
 <p v-else-if="status === 'pending'">{{ isGerman ? "Benutzer ist ausstehend " : "User is pending" }}</p>
 <p v-else>{{ isGerman ? "Benutzer ist inaktiv" : "User is inactive" }} </p>

 <form @submit.prevent="addTask">
  <label for="newTask"> {{ isGerman ? "Aufgabe hinzufügen:" : "Add Task:" }}</label>
  <input type="text" id="newTask" name="newTask" v-model="newTask"/>
  <button type="submit">{{ isGerman ? "Einreichen" : "Submit"}}</button>
 </form>

 <h3>{{ isGerman ? "Aufgaben:" : "Tasks:"}}</h3>
 <ul>
  <li v-for="(task, index) in tasks" :key="task">
    <span>
      {{ task }}
    </span>
    <button @click="deleteTask(index)">x</button>
  </li>
 </ul>

 <br />
 <button @click="toggleStatus">{{ isGerman ? "Status Ändern" : "Change Status"}}</button>
  </div>
</template>

<style>
.app-container {
  min-height: 100vh;
    padding: 20px;
    transition: background 0.3s, color 0.3s;
    position: relative;
    
}
.dark-theme {
    background-color: #1a1a1a;
    color: #ffffff;
  }

  /* Positioning the button in the top right */
  .theme-toggle {
    position: absolute;
    top: 20px;
    right: 20px;
    padding: 10px;
    cursor: pointer;
    border-radius: 8px;
    border: 1px solid #ccc;
  }

  .theme-language {
    position: absolute;
    top: 20px;
    right: 140px;
    padding: 10px;
    padding: auto;
    cursor: pointer;
    border-radius: 8px;
    border: 1px solid #ccc;
  }

  .btn {
    position: absolute;
    top: 20px;
    right: 200px;
    padding: 10px;
    padding: auto;
    cursor: pointer;
    border-radius: 8px;
    border: 1px solid #ccc;
    }

  /* Make sure inputs are visible in dark mode */
  .dark-theme input {
    background: #333;
    color: white;
    border: 1px solid #555;
  }
</style>