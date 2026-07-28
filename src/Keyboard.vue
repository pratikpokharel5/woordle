<script setup lang="ts">
const props = defineProps<{
  keypads: string[][];
  keypadState: Record<string, number>;
  disabled: boolean;
}>();

defineEmits<{
  getterLetter: [letter: string];
}>();

const stateClasses: Record<number, string> = {
  1: "correct",
  2: "incorrect",
  3: "not_included"
};

function getLetterLabel(letter: string) {
  const state = props.keypadState[letter];

  if (state === 1) return `${letter}, correct`;
  if (state === 2) return `${letter}, present in another position`;
  if (state === 3) return `${letter}, not in word`;
  return letter;
}
</script>

<template>
  <div class="keyboard_wrap" aria-label="Keyboard">
    <div class="keyboard">
      <button
        type="button"
        class="keypad"
        :class="stateClasses[props.keypadState[letter]]"
        v-for="letter in props.keypads[0]"
        :key="letter"
        :disabled="props.disabled"
        :aria-label="getLetterLabel(letter)"
        @click="$emit('getterLetter', letter)"
      >
        {{ letter }}
      </button>
    </div>

    <div class="keyboard">
      <button
        type="button"
        class="keypad"
        v-for="letter in props.keypads[1]"
        :key="letter"
        :class="stateClasses[props.keypadState[letter]]"
        :disabled="props.disabled"
        :aria-label="getLetterLabel(letter)"
        @click="$emit('getterLetter', letter)"
      >
        {{ letter }}
      </button>
    </div>

    <div class="keyboard">
      <button
        type="button"
        class="keypad keypad_wide"
        :disabled="props.disabled"
        aria-label="Enter guess"
        @click="$emit('getterLetter', 'ENTER')"
      >
        <svg
          viewBox="0 0 24 24"
          xmlns="http://www.w3.org/2000/svg"
          aria-hidden="true"
        >
          <title>enter</title>
          <path
            d="M20 4V10.5C20 14.09 17.09 17 13.5 17H7.83L10.92 20.09L9.5 21.5L4 16L9.5 10.5L10.91 11.91L7.83 15H13.5C16 15 18 13 18 10.5V4H20Z"
          />
        </svg>
      </button>

      <button
        type="button"
        class="keypad"
        :class="stateClasses[props.keypadState[letter]]"
        v-for="letter in props.keypads[2]"
        :key="letter"
        :disabled="props.disabled"
        :aria-label="getLetterLabel(letter)"
        @click="$emit('getterLetter', letter)"
      >
        {{ letter }}
      </button>

      <button
        type="button"
        class="keypad keypad_wide"
        :disabled="props.disabled"
        aria-label="Delete letter"
        @click="$emit('getterLetter', 'CLEAR')"
      >
        <svg
          viewBox="0 0 24 24"
          xmlns="http://www.w3.org/2000/svg"
          aria-hidden="true"
        >
          <title>close</title>
          <path
            d="M5,15.59L6.41,17L10,13.41L13.59,17L15,15.59L11.41,12L15,8.41L13.59,7L10,10.59L6.41,7L5,8.41L8.59,12L5,15.59M2,3A2,2 0 0,0 0,5V19A2,2 0 0,0 2,21H17C17.69,21 18.23,20.64 18.59,20.11L24,12L18.59,3.88C18.23,3.35 17.69,3 17,3H2M2,5H17L21.72,12L17,19H2V5Z"
          />
        </svg>
      </button>
    </div>
  </div>
</template>

<style scoped>
.keyboard_wrap {
  gap: 0.45rem;
  width: min(100%, 42rem);
  display: flex;
  padding: 0 0.5rem;
  margin: 2rem auto 0;
  flex-direction: column;
}

.keyboard {
  gap: clamp(0.25rem, 1.2vw, 0.5rem);
  display: flex;
  justify-content: center;
}

.keypad {
  border: 0;
  height: clamp(3rem, 11vw, 3.75rem);
  flex: 1 1 0;
  min-width: 0;
  max-width: 3.5rem;
  padding: 0;
  font-weight: bold;
  text-align: center;
  font-size: 0.875rem;
  line-height: 1;
  border-radius: 0.25rem;
  background-color: #d3d6da;
  transition:
    background-color 0.2s ease,
    color 0.2s ease,
    transform 0.12s ease;
}

.keypad_wide {
  flex-grow: 1.35;
}

.keypad svg {
  width: 1.25rem;
  height: 1.25rem;
  fill: currentColor;
  pointer-events: none;
}

.keypad:hover:not(:disabled) {
  cursor: pointer;
  transform: translateY(-1px);
}

.keypad:focus-visible {
  outline: 3px solid #000;
  outline-offset: 2px;
}

.keypad:disabled {
  cursor: default;
  opacity: 0.9;
}

.correct {
  color: white;
  background-color: #6aaa64;
}

.incorrect {
  color: white;
  background-color: #c9b458;
}

.not_included {
  border: none;
  color: white;
  background-color: #787c7e;
}

@media (max-width: 420px) {
  .keyboard_wrap {
    margin-top: 1.5rem;
  }

  .keypad {
    font-size: 0.75rem;
  }
}
</style>
