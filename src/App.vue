<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";

import { answers } from "./utils/words";
import { Board } from "./types";

import Appbar from "./Appbar.vue";
import Keyboard from "./Keyboard.vue";

const board = ref<Board[][]>([]);
const keypadState = ref<Record<string, number>>({});
const shakeTileState = ref(false);
const message = ref("");
const enteredWord = ref<string[]>([]);
const boardRowIdx = ref(0);
const boardColIdx = ref(0);
const hasUserWon = ref(false);
const wordOfTheDay = ref("");

const keypads = [
  "QWERTYUIOP".split(""),
  "ASDFGHJKL".split(""),
  "ZXCVBNM".split("")
];

let messageTimeout: ReturnType<typeof setTimeout>;
let shakeTimeout: ReturnType<typeof setTimeout>;

onMounted(() => {
  window.addEventListener("keydown", handleKeydown);

  initializeBoard();
  setWordOfTheDay();
});

onUnmounted(() => window.removeEventListener("keydown", handleKeydown));

function initializeBoard() {
  board.value = Array.from({ length: 6 }, () =>
    Array.from({ length: 5 }, () => ({ letter: "", state: -1 }))
  );
}

function setWordOfTheDay() {
  const idx = Math.floor(Math.random() * answers.length);
  wordOfTheDay.value = answers[idx].toUpperCase();

  if (import.meta.env.DEV) {
    console.log(wordOfTheDay.value);
  }
}

function handleKeydown(e: KeyboardEvent) {
  // If user has won or has exhausted all 6 rows
  if (hasUserWon.value || boardRowIdx.value > 5) return;

  if (e.ctrlKey || e.metaKey || e.altKey) return;

  const key = e.key.toUpperCase();

  if (key === "ENTER") {
    e.preventDefault();
    getLetter("ENTER");
  } else if (key === "BACKSPACE") {
    e.preventDefault();
    getLetter("CLEAR");
  } else if (/^[A-Z]$/.test(key)) {
    e.preventDefault();
    getLetter(key);
  }
}

function getLetter(letter: string) {
  // Prevent on-screen keyboard interaction if game is over
  if (hasUserWon.value || boardRowIdx.value > 5) return;

  if (letter === "ENTER") {
    compareLetters();
  } else if (letter === "CLEAR") {
    removeLetterFromBoard();
  } else {
    addLetterToBoard(letter);
  }
}

function addLetterToBoard(letter: string) {
  if (boardColIdx.value > 4) {
    return;
  }

  board.value[boardRowIdx.value][boardColIdx.value].letter = letter;
  boardColIdx.value++;
  enteredWord.value.push(letter);
}

function removeLetterFromBoard() {
  if (boardColIdx.value === 0) {
    return;
  }

  boardColIdx.value--;
  board.value[boardRowIdx.value][boardColIdx.value].letter = "";
  enteredWord.value.pop();
}

function handleKeypadsWords(letter: string, state: number) {
  const currentState = keypadState.value[letter];

  // Prevent downgrading a green(1) to anything, or a yellow(2) to a gray(3)
  if (currentState === 1) {
    return;
  }

  if (currentState === 2 && state === 3) {
    return;
  }

  keypadState.value[letter] = state;
}

function showMessage(msg: string, duration = 1500) {
  message.value = msg;

  clearTimeout(messageTimeout);

  messageTimeout = setTimeout(() => {
    message.value = "";
  }, duration);
}

function compareLetters() {
  if (boardColIdx.value !== 5) {
    shakeTileState.value = true;

    showMessage("Not enough letters.");

    clearTimeout(shakeTimeout);

    shakeTimeout = setTimeout(() => {
      shakeTileState.value = false;
    }, 1000);

    return;
  }

  const word = enteredWord.value.join("").toLowerCase();

  if (!answers.includes(word)) {
    shakeTileState.value = true;

    showMessage("Not in word list.");

    clearTimeout(shakeTimeout);

    shakeTimeout = setTimeout(() => {
      shakeTileState.value = false;
    }, 1000);

    return;
  }

  const wordUpper = word.toUpperCase();
  const targetWord = wordOfTheDay.value;

  const letterCounts: Record<string, number> = {};

  for (const char of targetWord) {
    letterCounts[char] = (letterCounts[char] || 0) + 1;
  }

  const currentRow = board.value[boardRowIdx.value];

  // First pass: find correct letters
  for (let i = 0; i < 5; i++) {
    if (targetWord[i] === wordUpper[i]) {
      currentRow[i].state = 1;
      handleKeypadsWords(wordUpper[i], 1);
      letterCounts[wordUpper[i]]--;
    }
  }

  // Second pass: find incorrect positions and not found
  for (let i = 0; i < 5; i++) {
    if (currentRow[i].state === 1) continue;

    const letter = wordUpper[i];

    if (targetWord.includes(letter) && letterCounts[letter] > 0) {
      currentRow[i].state = 2; // Yellow
      handleKeypadsWords(letter, 2);
      letterCounts[letter]--;
    } else {
      currentRow[i].state = 3; // Gray
      handleKeypadsWords(letter, 3);
    }
  }

  hasUserWon.value = wordUpper === targetWord;

  if (hasUserWon.value) {
    displayResult();
    return;
  }

  // Check if the user just used their 6th attempt (idx 5)
  if (boardRowIdx.value === 5) {
    displayResult();
    return;
  }

  enteredWord.value = [];
  boardRowIdx.value++;
  boardColIdx.value = 0;
}

function displayResult() {
  let msg = "";

  if (hasUserWon.value) {
    if (boardRowIdx.value === 0) {
      msg = "WELL DONE! YOU ARE THE CHOSEN ONE!!!";
    } else if (boardRowIdx.value === 1) {
      msg = "IMPRESSIVE! When did you become so good at this!!!";
    } else if (boardRowIdx.value === 2) {
      msg = "GOOD! You are a smart person, I get it!!!";
    } else if (boardRowIdx.value === 3) {
      msg = "NOT BAD! Not bad at all!!!";
    } else {
      msg = "WOW! You finally got it at the end, cheers!!!";
    }
  } else {
    msg =
      "YOU LOST! Do you even know how to play this game!!!\nWord of the Day: " +
      wordOfTheDay.value;

    // Increment to 6 here to lock the board and prevent user from typing during the 3-second result timeout
    boardRowIdx.value = 6;
  }

  showMessage(msg, 3000);

  setTimeout(() => {
    enteredWord.value = [];
    boardRowIdx.value = 0;
    boardColIdx.value = 0;
    hasUserWon.value = false;
    keypadState.value = {};

    initializeBoard();
    setWordOfTheDay();
  }, 3000);
}
</script>

<template>
  <div class="toast_alert" v-if="message">
    <div>{{ message }}</div>
  </div>

  <div class="container pb-5">
    <Appbar />

    <div class="row g-0 justify-content-center">
      <div class="col-9 col-md-7 col-lg-5 col-xl-4">
        <div class="board" v-for="(row, rIndex) in board" :key="rIndex">
          <div
            class="tile"
            :class="[
              { entered: tile.letter !== '' && tile.state === -1 },
              { correct_pos: tile.state === 1 },
              { incorrect_pos: tile.state === 2 },
              { not_included: tile.state === 3 },
              { tile_shake: shakeTileState && rIndex === boardRowIdx }
            ]"
            v-for="(tile, cIndex) in row"
            :key="cIndex"
          >
            {{ tile.letter }}
          </div>
        </div>
      </div>
    </div>

    <Keyboard
      :keypads="keypads"
      :keypad-state="keypadState"
      @getterLetter="getLetter"
    ></Keyboard>
  </div>
</template>

<style>
html,
body,
#app {
  height: 100%;
}

.toast_alert {
  top: 0.5rem;
  width: 100%;
  z-index: 10;
  display: flex;
  position: fixed;
  justify-content: center;
}

.toast_alert div {
  color: white;
  padding: 0.5rem;
  font-size: 0.875rem;
  border-radius: 0.5rem;
  background-color: #000;
}

.board {
  gap: 0.5rem;
  display: flex;
  margin-top: 0.5rem;
  justify-content: center;
}

.tile {
  height: 3rem;
  width: 3.5rem;
  display: grid;
  place-items: center;
  border: 1px solid #dfdfdf;
}

.entered {
  border: 2px solid #787c7e;
  animation: entered_anim 0.2s forwards;
}

@keyframes entered_anim {
  0% {
    transform: scale(1.2);
  }

  100% {
    transform: scale(1);
  }
}

.tile_shake {
  animation: shake_anim 0.5s;
}

@keyframes shake_anim {
  0% {
    transform: translate(1px, 1px) rotate(0deg);
  }

  10% {
    transform: translate(-1px, -2px) rotate(-1deg);
  }

  20% {
    transform: translate(-3px, 0px) rotate(1deg);
  }

  30% {
    transform: translate(3px, 2px) rotate(0deg);
  }

  40% {
    transform: translate(1px, -1px) rotate(1deg);
  }

  50% {
    transform: translate(-1px, 2px) rotate(-1deg);
  }

  60% {
    transform: translate(-3px, 1px) rotate(0deg);
  }

  70% {
    transform: translate(3px, 1px) rotate(-1deg);
  }

  80% {
    transform: translate(-1px, -1px) rotate(1deg);
  }

  90% {
    transform: translate(1px, 2px) rotate(0deg);
  }

  100% {
    transform: translate(1px, -2px) rotate(-1deg);
  }
}

.correct_pos {
  color: white;
  border: 2px solid #6aaa64;
  background-color: #6aaa64;
}

.incorrect_pos {
  color: white;
  border: 2px solid #c9b458;
  background-color: #c9b458;
}

.not_included {
  color: white;
  border: 2px solid #787c7e;
  background-color: #787c7e;
}
</style>
