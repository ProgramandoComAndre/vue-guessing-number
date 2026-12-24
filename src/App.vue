<template>
  <h1 class="game-title">Guessing Number Game</h1>
  <p class="instructions">Guess a number between 1 and 100</p>
  <div class="input-row">
    <input placeholder="Input your guess" type="text" v-model="guess"/>
    <button @click="guessNumber">🧐Guess</button>
    
  </div>
  <p class="guess-hint">{{guessHint}}</p>
</template>

<script setup>
import { ref } from 'vue';

  const number = 1 + Math.round(Math.random() * 100);
  const guess = ref("")
  const guessHint = ref("")
  function guessNumber() {
    const convertedGuess = parseInt(guess.value)
    if(convertedGuess === number) {
      guessHint.value = `Congrats! The number was ${number}`
    }
    else if(number > convertedGuess) {
      guessHint.value = `The number is greater than your guess: ${convertedGuess} `
    }
    else {
      guessHint.value = `The number is less than your guess: ${convertedGuess}`
    }

    guess.value = ""
    
  }
</script>

<style scoped>
  p{
    font-family: sans-serif;
  }
  .game-title {
    text-align: center;
    font-family: sans-serif;
  }
  .guess-hint {
    text-align: center;
  }
  .instructions {
    text-align: center;
  }
  .input-row {
    display: flex;
    gap: 1rem;
    align-items: center;
    justify-content: center;
  }

  .input-row input {
    width: 50%;
    padding: 0.5rem;
    border-radius: 2rem;
    border: 0.1rem solid #ccc;
  }
  .input-row button {
    border: 0.1rem solid #ccc;
    background: transparent ;
    border-radius: 1rem;
    font-size: 1.5rem;

  }
  .input-row button:hover {
    
    background: #eee ;
    border-radius: 1rem;
    font-size: 1.5rem;
  }
</style>
