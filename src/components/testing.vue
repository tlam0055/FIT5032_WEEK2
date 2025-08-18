<template>
  <div>
    <button @click="showMessage = !showMessage">Toggle Message</button>
    <p v-if="showMessage">✨ You're a Vue superstar! ✨</p>
    <p v-else>Click the button to see a message.</p>
  </div>
</template>

<script setup>
import { ref } from "vue"

const showMessage = ref(false)
</script>