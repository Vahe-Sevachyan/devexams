<script setup>

import { ref, computed } from 'vue';
import quizes from './data/quizes.json'
import QuizCard from './components/QuizCard.vue';

const quizData = ref(quizes);
const search = ref("");

const filteredQuizes = computed (()=>
  quizData.value.filter((quiz)=>
    quiz.name.toLowerCase().includes(search.value.toLocaleLowerCase())
  )
)

</script>

<template>
  <div class="container">
    <header>
      <h1>Quizes</h1>
      <input v-model="search" type="text" placeholder="Search..." >
    </header>
    <div class="options-container">
      <!-- <QuizCard v-for="quiz in filteredQuizes"
      :key="quiz.id"
      :img="quiz.img"
      :alt="quiz.name"
      :title="quiz.name"
      :questionsQuantity="quiz.questions.length"
      /> -->
      <QuizCard v-for="quiz in filteredQuizes" :key="quiz.id"  :quiz="quiz"/>
    </div>
  </div>
</template>

<style scoped>
  .container {
    max-width: 1000px;
    margin: 0 auto
  }

  header {
    margin-bottom: 10px;
    margin-top: 30px;
    display: flex;
    align-items: center;
  }

  header h1 {
    font-weight: bold;
    margin-right: 30px;
  }

  header input {
    border: none;
    background-color: rgba(128,128,128,0.1);
    padding: 10px;
    border-radius: 5px;
  }

  .options-container {
    display: flex;
    flex-wrap: wrap;
    margin-top: 40px;
  }



</style>
