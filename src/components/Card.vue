<script setup lang="ts">
import type { CardData, CardState } from '../types'

const { index, card, state } = defineProps<{
  index: number
  card: CardData
  state: CardState
}>()

const emit = defineEmits<{
  open: [index: number]
  tip: [index: number]
}>()

function openCard(index: number) {
  emit('open', index)
}
</script>

<template>
  <div class="card" @click="openCard(index)">
       <div class="flip-card-inner" :class="state">
        <div class="flip-card-front">
               {{card.icon}}
        </div>
        <div class="flip-card-back">
          <span class="tip" @click.stop="emit('tip', index)">?</span>
        </div>
      </div>
    </div>
</template>

<style>

  .card {
    display: flex;
    justify-content: center;
    align-items: center;
    width: 100%;
    height: 100%;
    border-radius: 20px;
    font-size: 40px;
    perspective: 1000px;
    background-color: transparent;
    cursor: pointer;
  }

  .flip-card-inner {
    position: relative;
    width: 100%;
    height: 100%;
    text-align: center;
    transition: transform 0.6s;
    transform-style: preserve-3d;
  }

  .closed {
    transform: rotateY(180deg);
  }

  .guessed {
    background-color: gold;
  }

  .flip-card-front,
  .flip-card-back {
    position: absolute;
    width: 100%;
    height: 100%;
    -webkit-backface-visibility: hidden;
    backface-visibility: hidden;
    border-radius: 12px;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1);
  }

  .flip-card-front {
    background-color: #f4f4f9;
    color: #333;
  }

  .flip-card-back {
    background-color: #2563eb;
    color: white;
    transform: rotateY(180deg);
    position: relative;
  }

  .tip {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 30px;
    width: 30px;
    border-radius: 50px;
    border: 1px solid white;
    font-size: 20px;
    position: absolute;
    right: 10px;
    top: 10px;
    cursor: pointer;
  }

</style>
