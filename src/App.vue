<script setup>
import { ref } from 'vue'
import LevelOne from './components/LevelOne.vue'

const message = ref('Hello from App')
const eventLog = ref([])

function handleLevelThreePing(payload) {
  eventLog.value.unshift({
    id: Date.now(),
    text: `App received: ${payload}`,
  })
}
</script>

<template>
  <main class="page">
    <section class="panel">
      <p class="eyebrow">Vue 3.4.27</p>
      <h1>Three-Level Component Debug Page</h1>

      <label class="field">
        <span>Parent message</span>
        <input v-model="message" type="text" />
      </label>

      <LevelOne :message="message" @level-three-ping="handleLevelThreePing" />
    </section>

    <aside class="log">
      <h2>Event log</h2>
      <p v-if="eventLog.length === 0" class="empty">No events yet.</p>
      <ul v-else>
        <li v-for="item in eventLog" :key="item.id">{{ item.text }}</li>
      </ul>
    </aside>
  </main>
</template>
