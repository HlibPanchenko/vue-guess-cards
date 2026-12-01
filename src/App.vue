<script setup lang="ts">
import { ref, watch, computed, onUnmounted, useTemplateRef } from 'vue'
import Card from './components/Card.vue'
import TipModal from './components/TipModal.vue'
import type { CardData, CardState } from './types'

// Keep the timer id so it can be cancelled on reset
let closeTimer: ReturnType<typeof setTimeout> | undefined

// Cancel the timer when the component is unmounted
onUnmounted(() => clearTimeout(closeTimer))

const images: CardData[] = [
  { icon: '🍎', name: 'apple' },
  { icon: '🍌', name: 'banana' },
  { icon: '🍇', name: 'grapes' },
  { icon: '🍓', name: 'strawberry' },
  { icon: '🍉', name: 'watermelon' },
  { icon: '🍊', name: 'orange' },
  { icon: '🥕', name: 'carrot' },
  { icon: '🍅', name: 'tomato' }
]

const modalRef = useTemplateRef<InstanceType<typeof TipModal>>('modal')
const openedCards = ref(new Set<number>())
const matchedCards = ref(new Set<number>())
const steps = ref(0)
const initialShow = ref(false)

const cards = ref<CardData[]>([...images, ...images])

const getState = (id: number): CardState => {
  if (matchedCards.value.has(id)) {
    return 'guessed'
  }

  if (openedCards.value.has(id)) {
    return 'opened'
  }

  return 'closed'
}

const end = computed(() => matchedCards.value.size === cards.value.length)

const isTwoCardsOpened = computed(() => openedCards.value.size === 2 && !initialShow.value)

watch(isTwoCardsOpened, (isTwo) => {
  if (!isTwo) return

  steps.value++

  if (openedCards.value.size < 2) return

  const [firstIndex, secondIndex] = openedCards.value

  if (cards.value[firstIndex].name === cards.value[secondIndex].name) {
    matchedCards.value.add(firstIndex)
    matchedCards.value.add(secondIndex)

    openedCards.value.clear()
  } else {
    closeTimer = setTimeout(() => openedCards.value.clear(), 1000)
  }
})

const shuffleCards = () => {
  cards.value.sort(() => Math.random() - 0.5)
}

const resetGame = () => {
  clearTimeout(closeTimer)
  steps.value = 0
  matchedCards.value.clear()
  openedCards.value.clear()
  initialShow.value = false
}

const showCards = () => {
  initialShow.value = true
  const ids = cards.value.map((_, i) => i)

  openedCards.value = new Set(ids)

  closeTimer = setTimeout(() => {
    openedCards.value.clear()
    initialShow.value = false
  }, 1000)
}

const startGame = () => {
  resetGame()
  shuffleCards()
  showCards()
}

const openCard = (id: number) => {
  if (initialShow.value) return            // the initial reveal is in progress
  if (openedCards.value.size >= 2) return  // waiting for the pair to close
  if (openedCards.value.has(id)) return    // already open
  if (matchedCards.value.has(id)) return   // already matched
  openedCards.value.add(id)
}

const openTipModal = (index: number) => {
  const currentCard = cards.value[index]

  modalRef.value?.openModal(currentCard)
}
</script>

<template>
  <div class="info">Steps: {{steps}}</div>
  <div v-if="end" class="info">Победа</div>
  <div id="cards">
    <Card v-for="(card, i) in cards"
      class="card"
      :key="i"
      :card="card"
      :index="i"
      :state="getState(i)"
      @open="openCard"
      @tip="openTipModal"
      >
    </Card>
  </div>
  <div id="actions">
    <button type="button" @click="startGame">Start Game</button>
  </div>
  <TipModal ref="modal"></TipModal>
</template>

<style>
  .info {
    margin-top: 40px;
    margin-bottom: 40px;
  }

  #cards {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    grid-template-rows: repeat(4, 100px);
    gap: 10px;
  }

  #actions {
    display: flex;
    justify-content: center;
    margin-top: 40px;
  }

  button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 0.5rem;
      padding: 0.625rem 1.25rem;
      appearance: none;
      background-color: #2563eb;
      color: #ffffff;
      border: 1px solid transparent;
      border-radius: 0.375rem;
      cursor: pointer;
    }

</style>
