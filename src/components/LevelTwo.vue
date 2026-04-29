<script setup lang="ts">
import { computed, ref } from 'vue'
import LevelThree from './LevelThree.vue'

const props = defineProps<{
  message: string
}>()

const emit = defineEmits<{
  'level-three-ping': [payload: string]
}>()
const localMessage = ref('LevelTwo local ref message')

const levelThreeMessage = computed(() => {
  return `${localMessage.value} -> readonly computed get`
})

const levelThreeMessage2 = computed(() => {
  return {
    levelThreeMessage,
  }
})

const refaaa = ref('123');
window.refaaa = refaaa

const computedMessage = computed(() => {
  const a = `${props.message} -> LevelTwo computed`
  return a
})
const comutedkkkkkk = computed(() => {
  const a = refaaa.value
  localMessage.value = Date.now().toString()
  return '123'
})
</script>

<template>
  <section class="component-box level-two">
    <header>
      <span class="level">Level 2</span>
      <strong>LevelTwo.vue</strong>
    </header>

    <p>Received from LevelOne: {{ message }}</p>

    <LevelThree
      :message="levelThreeMessage2"
      @level-three-ping="emit('level-three-ping', $event)"
    >
      <p>Original props.message from LevelTwo: {{ computedMessage }}</p>
      <p>Original props.message from LevelTwo: {{ comutedkkkkkk }}</p>
    </LevelThree>
  </section>
</template>
