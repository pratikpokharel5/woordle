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
const isInputLocked = ref(false);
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
let resultTimeout: ReturnType<typeof setTimeout>;
const revealTimeouts: ReturnType<typeof setTimeout>[] = [];

onMounted(() => {
  window.addEventListener("keydown", handleKeydown);

  initializeBoard();
  setWordOfTheDay();
});

onUnmounted(() => {
  window.removeEventListener("keydown", handleKeydown);

  clearTimeout(messageTimeout);
  clearTimeout(shakeTimeout);
  clearTimeout(resultTimeout);
  clearRevealTimeouts();
});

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
  if (isInputLocked.value || hasUserWon.value || boardRowIdx.value > 5) return;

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
  if (isInputLocked.value || hasUserWon.value || boardRowIdx.value > 5) return;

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

function triggerInvalidGuess(msg: string) {
  shakeTileState.value = true;
  showMessage(msg);

  clearTimeout(shakeTimeout);

  shakeTimeout = setTimeout(() => {
    shakeTileState.value = false;
  }, 1000);
}

function clearRevealTimeouts() {
  while (revealTimeouts.length) {
    clearTimeout(revealTimeouts.pop());
  }
}

function getTileStateLabel(state: number) {
  if (state === 1) return "correct";
  if (state === 2) return "present in another position";
  if (state === 3) return "not in word";
  return "empty";
}

function getTileAriaLabel(rowIndex: number, colIndex: number) {
  const tile = board.value[rowIndex]?.[colIndex];

  if (!tile?.letter) {
    return `Row ${rowIndex + 1}, column ${colIndex + 1}, empty`;
  }

  return `Row ${rowIndex + 1}, column ${colIndex + 1}, ${tile.letter}, ${getTileStateLabel(tile.state)}`;
}

function revealCurrentRow(states: number[], guessedWord: string) {
  isInputLocked.value = true;
  clearRevealTimeouts();

  const currentRow = board.value[boardRowIdx.value];

  states.forEach((state, index) => {
    const timeout = setTimeout(() => {
      currentRow[index].state = state;
      handleKeypadsWords(currentRow[index].letter, state);
    }, index * 300);

    revealTimeouts.push(timeout);
  });

  const finishTimeout = setTimeout(
    () => {
      hasUserWon.value = guessedWord === wordOfTheDay.value;

      if (hasUserWon.value || boardRowIdx.value === 5) {
        displayResult();
        return;
      }

      enteredWord.value = [];
      boardRowIdx.value++;
      boardColIdx.value = 0;
      isInputLocked.value = false;
    },
    states.length * 300 + 150
  );

  revealTimeouts.push(finishTimeout);
}

function compareLetters() {
  if (boardColIdx.value !== 5) {
    triggerInvalidGuess("Not enough letters.");
    return;
  }

  const word = enteredWord.value.join("").toLowerCase();

  if (!answers.includes(word)) {
    triggerInvalidGuess("Not in word list.");
    return;
  }

  const wordUpper = word.toUpperCase();
  const targetWord = wordOfTheDay.value;

  const letterCounts: Record<string, number> = {};
  const rowStates = Array.from({ length: 5 }, () => 3);

  for (const char of targetWord) {
    letterCounts[char] = (letterCounts[char] || 0) + 1;
  }

  // First pass: find correct letters
  for (let i = 0; i < 5; i++) {
    if (targetWord[i] === wordUpper[i]) {
      rowStates[i] = 1;
      letterCounts[wordUpper[i]]--;
    }
  }

  // Second pass: find incorrect positions and not found
  for (let i = 0; i < 5; i++) {
    if (rowStates[i] === 1) continue;

    const letter = wordUpper[i];

    if (targetWord.includes(letter) && letterCounts[letter] > 0) {
      rowStates[i] = 2; // Yellow
      letterCounts[letter]--;
    }
  }

  revealCurrentRow(rowStates, wordUpper);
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
      "YOU LOST! Do you even know how to play this game!!!\nWord: " +
      wordOfTheDay.value;

    // Increment to 6 here to lock the board and prevent user from typing during the 3-second result timeout
    boardRowIdx.value = 6;
  }

  isInputLocked.value = true;
  showMessage(msg, 3000);

  resultTimeout = setTimeout(() => {
    enteredWord.value = [];
    boardRowIdx.value = 0;
    boardColIdx.value = 0;
    hasUserWon.value = false;
    isInputLocked.value = false;
    keypadState.value = {};

    initializeBoard();
    setWordOfTheDay();
  }, 3000);
}
</script>

<template>
  <div
    role="status"
    aria-live="polite"
    aria-atomic="true"
    class="toast_alert"
    v-if="message"
  >
    <div>{{ message }}</div>
  </div>

  <div class="container pb-5">
    <Appbar />

    <h1 class="visually-hidden">Woordle</h1>

    <div class="row g-0 justify-content-center">
      <div class="col-12 col-sm-10 col-md-7 col-lg-5 col-xl-4">
        <div
          role="grid"
          class="board"
          aria-rowcount="6"
          aria-colcount="5"
          aria-label="Woordle board"
        >
          <div
            role="row"
            class="board_row"
            v-for="(row, rIndex) in board"
            :key="rIndex"
          >
            <div
              class="tile"
              role="gridcell"
              :aria-label="getTileAriaLabel(rIndex, cIndex)"
              :class="[
                { entered: tile.letter !== '' && tile.state === -1 },
                { correct_pos: tile.state === 1 },
                { incorrect_pos: tile.state === 2 },
                { not_included: tile.state === 3 },
                { tile_shake: shakeTileState && rIndex === boardRowIdx },
                { tile_reveal: tile.state !== -1 }
              ]"
              v-for="(tile, cIndex) in row"
              :key="cIndex"
            >
              {{ tile.letter }}
            </div>
          </div>
        </div>
      </div>
    </div>

    <Keyboard
      :keypads="keypads"
      :keypad-state="keypadState"
      :disabled="isInputLocked"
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
  max-width: min(90vw, 32rem);
  text-align: center;
  white-space: pre-line;
}

.board {
  gap: clamp(0.25rem, 1.5vw, 0.5rem);
  display: flex;
  padding: 0 0.75rem;
  margin-top: 0.75rem;
  flex-direction: column;
}

.board_row {
  gap: clamp(0.25rem, 1.5vw, 0.5rem);
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  justify-content: center;
}

.tile {
  width: 100%;
  aspect-ratio: 1 / 1;
  min-width: 0;
  max-height: 4rem;
  display: grid;
  place-items: center;
  border: 1px solid #dfdfdf;
  font-size: 1.5rem;
  font-weight: 700;
  line-height: 1;
  text-transform: uppercase;
  transition: border-color 0.2s ease;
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

.tile_reveal {
  animation: reveal_anim 0.6s ease both;
}

@keyframes reveal_anim {
  0% {
    transform: rotateX(0deg);
  }

  49% {
    transform: rotateX(90deg);
  }

  50% {
    transform: rotateX(90deg);
  }

  100% {
    transform: rotateX(0deg);
  }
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

.visually-hidden {
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  border: 0;
  overflow: hidden;
  position: absolute;
  white-space: nowrap;
  clip: rect(0, 0, 0, 0);
}

@media (max-width: 420px) {
  .tile {
    font-size: 1.25rem;
  }
}
</style>
