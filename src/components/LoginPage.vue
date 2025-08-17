
<script setup>

import { ref } from 'vue'
import HelloWorld from './HelloWorld.vue'
import './LoginPage.css'


const username = ref('')
const password = ref('')
const error = ref('')
const success = ref('')
const attempt = ref(4)
const loggedIn = ref(false)

function validate() {
  if (username.value === 'asd' && password.value === '123') {
    success.value = 'Login successful!'
    error.value = ''
    loggedIn.value = true
  } else {
    attempt.value--
    error.value = `You have ${attempt.value} attempt(s) left.`
    success.value = ''
    if (attempt.value === 0) {
      error.value = 'No attempts left. Login disabled.'
    }
  }
}
</script>

<template>
  <div class="BG">
    <h1 class="heading1">ORCHID</h1>
    <div class="loginBG">
        <form v-if="!loggedIn" class="welcomeForm">
            <h1 class="welcomeNote-title">Welcome</h1>
            <p>Welcome to our world</p>
        </form>
      <div v-if="!loggedIn" class="login">
        <form @submit.prevent="validate">
          <h1 class="login-title">LOG IN</h1>
          <div v-if="error" class="error">{{ error }}</div>
          <div v-if="success" class="success">{{ success }}</div>
          <label for="username">USERNAME</label>
          <input id="username" v-model="username" type="text" :disabled="attempt === 0" placeholder="username" />
          <label for="password">PASSWORD</label>
          <input id="password" v-model="password" type="password" :disabled="attempt === 0" placeholder="password" />
          <button class="animated-button" type="submit" :disabled="attempt === 0" title="Login to the Application">SUBMIT</button>
          <a href="#" class="forgot-link">forgot password</a>
        </form>
        <div v-if="attempt === 0" class="disabled-msg">Login disabled after 4 failed attempts.</div>
      </div>
      <div v-else>
        <HelloWorld msg="Welcome!" />
      </div>
    </div>
  </div>
</template>

