<script setup lang="ts">
import type { ComputedRef } from 'vue'

const props = defineProps<{
  message: Record<string, ComputedRef<string>>
}>()

const emit = defineEmits<{
  'level-three-ping': [payload: string]
}>()

const {
  levelThreeMessage,
} = props.message

function pingParentChain() {
  emit(
    'level-three-ping',
    `${props.message.levelThreeMessage.value} -> LevelThree button clicked`,
  )
}
</script>

<template>
  <section class="component-box level-three">
    <header>
      <span class="level">Level 3</span>
      <strong>LevelThree.vue</strong>
    </header>

    <div class="computed-list">
      <p>{{ levelThreeMessage }}</p>
    </div>
    <slot />
    <button type="button" @click="pingParentChain">Emit to App</button>
  </section>
</template>
