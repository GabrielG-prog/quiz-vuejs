<script setup>
import {onMounted, ref} from 'vue';
import Quiz from './components/Quiz.vue';

const quiz = ref(null)
const state = ref('loading')

onMounted(() => {
  fetch('../public/quiz.json')
    .then(r => {
      if (r.ok) {
        return r.json()
      }
      throw new Error('Impossible de récupérer le json')
    })
    .then(data => {
      quiz.value = data
      state.value = 'idle'
    })
    .catch(e => {
      state.value = 'error'
    })
})
</script>

<template>
  <div class="container">
    <div v-if="state == 'error'">Impossible de charger le quiz</div>
    <div :aria-busy="state =='loading'"><Quiz :quiz="quiz" v-if="quiz" /></div>
  </div>
</template>

<style scoped>
.container {
  margin-top: 2rem;
}
</style>
