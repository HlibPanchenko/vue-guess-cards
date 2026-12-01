<script setup lang="ts">
import { ref } from 'vue'
import type { CardData } from '../types'

const isOpen = ref(false)
const info = ref<Partial<CardData>>({})

const openModal = (card: CardData) => {
  info.value = card

  isOpen.value = true
}

const closeModal = () => {
  isOpen.value = false
}

defineExpose({
  openModal
})
</script>

<template>
  <div id="css-modal" class="modal-overlay" :class="{ open: isOpen }">
  <div class="modal-box">
    <h2>Card information</h2>
    <p>{{info.name}} - {{info.icon}}</p>
    <button class="btn" @click="closeModal">Close</button>
  </div>
</div>
</template>

<style>
  .modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  opacity: 0;
  visibility: hidden;
  transition: opacity 0.2s ease;
}

.modal-overlay.open {
  opacity: 1;
  visibility: visible;
}

.modal-box {
  background: white;
  padding: 24px;
  border-radius: 8px;
  max-width: 400px;
  width: 90%;
}

</style>
