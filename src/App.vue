<template>
  <h1 class="game-title">Guessing Number Game</h1>
  <p class="instructions">Guess a number between 1 and 100</p>
  <div class="input-row">
    <input placeholder="Input your guess" type="text"/>
    <button>🧐Guess</button>
    
  </div>
  <p class="guess-hint">Less than 100</p>
</template>

<script setup></script>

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
