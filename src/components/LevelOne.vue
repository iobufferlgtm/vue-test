<script setup lang="ts">
import LevelTwo from './LevelTwo.vue'

defineProps<{
  message: string
}>()

const emit = defineEmits<{
  'level-three-ping': [payload: string]
}>()
</script>

<template>
  <section class="component-box level-one">
    <header>
      <span class="level">Level 1</span>
      <strong>LevelOne.vue</strong>
    </header>

    <p>Received from App: {{ message }}</p>

    <LevelTwo
      :message="`${message} -> LevelOne`"
      @level-three-ping="emit('level-three-ping', $event)"
    />
  </section>
</template>
