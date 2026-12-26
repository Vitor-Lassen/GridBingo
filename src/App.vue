<script setup>
import { computed, onUnmounted, reactive, ref, watch } from 'vue';

const gameType = ref('bingo');
const gameNumbers = reactive({
  bingo: Array(75).fill(null),
  tambola: Array(90).fill(null)
});
const lastNumbers = reactive({ bingo: null, tambola: null });
const numberInput = ref('');
const autoRunning = ref(false);
let autoTimer = null;
const gameConfig = computed(() => gameType.value === 'bingo'
  ? { label: 'Bingo', max: 75 }
  : { label: 'Tambola', max: 90 });
const numbers = computed(() => gameNumbers[gameType.value]);
const lastNumber = computed(() => lastNumbers[gameType.value]);
const grid = computed(() => ({
  B: numbers.value.slice(0, 15),
  I: numbers.value.slice(15, 30),
  N: numbers.value.slice(30, 45),
  G: numbers.value.slice(45, 60),
  O: numbers.value.slice(60, 75)
}));
const availableNumbers = computed(() => numbers.value
  .map((number, index) => number === null ? index + 1 : null)
  .filter(number => number !== null));

const addNumber = (num) => {
  if (!Number.isInteger(num) || num < 1 || num > gameConfig.value.max) {
    alert(`Por favor, insira um número válido entre 1 e ${gameConfig.value.max}.`);
    return;
  }
  if (numbers.value[num - 1] !== null) {
    alert('Este número já foi sorteado.');
    return;
  }

  numbers.value[num - 1] = num;
  lastNumbers[gameType.value] = num;
  if (availableNumbers.value.length === 0) stopAuto();
};

const addChosenNumber = () => {
  const num = Number(numberInput.value);
  if (numberInput.value === '' || !Number.isInteger(num) || num < 1 || num > gameConfig.value.max) {
    alert(`Por favor, insira um número válido entre 1 e ${gameConfig.value.max}.`);
    numberInput.value = '';
    return;
  }
  if (numbers.value[num - 1] !== null) {
    alert('Este número já foi sorteado.');
    numberInput.value = '';
    return;
  }
  addNumber(num);
  numberInput.value = '';
};

const drawRandomNumber = () => {
  if (availableNumbers.value.length === 0) {
    stopAuto();
    return;
  }

  const index = Math.floor(Math.random() * availableNumbers.value.length);
  const number = availableNumbers.value[index];
  addNumber(number);
};

const stopAuto = () => {
  if (autoTimer !== null) {
    clearInterval(autoTimer);
    autoTimer = null;
  }
  autoRunning.value = false;
};

const toggleAuto = () => {
  if (autoRunning.value) {
    stopAuto();
    return;
  }
  if (availableNumbers.value.length === 0) return;

  autoRunning.value = true;
  drawRandomNumber();
  if (autoRunning.value) {
    autoTimer = setInterval(drawRandomNumber, 2000);
  }
};

const restart = () => {
  if (confirm(`Deseja reiniciar a partida de ${gameConfig.value.label}?`)) {
    stopAuto();
    numbers.value.fill(null);
    lastNumbers[gameType.value] = null;
    numberInput.value = '';
  }
};

watch(gameType, () => {
  stopAuto();
  numberInput.value = '';
});

onUnmounted(stopAuto);
</script>

<template>
  <div id="app">
    <div class="header" aria-live="polite">
    <label class="game-selector">
      Jogo
      <select v-model="gameType">
        <option value="bingo">Bingo (1–75)</option>
        <option value="tambola">Tambola (1–90)</option>
      </select>
    </label>
      <template v-if="lastNumber !== null">
      <span>Último número sorteado</span>
        <strong>{{ lastNumber }}</strong>
      </template>
    </div>
    <div v-if="gameType === 'bingo'" class="bingo-grid">
    <div v-for="letter in ['B', 'I', 'N', 'G', 'O']" :key="letter" class="numbers">
      <h1>{{ letter }}</h1>
      <div
        v-for="(n, index) in grid[letter]"
        :key="index"
        class="number"
        :class="{ 'last-number': lastNumber !== null && n === lastNumber }"
      >
        {{ n }}
      </div>
      </div>
    </div>
    <div v-else class="tambola-grid">
    <div
      v-for="(n, index) in numbers"
      :key="index"
      class="number"
      :class="{ 'last-number': lastNumber !== null && n === lastNumber }"
    >
      {{ n }}
    </div>
    </div>
    <div class="footer">
    <button class="restart-btn" @click="restart">Reiniciar</button>
    <div class="draw-controls">
      <input
        v-model="numberInput"
        type="number"
        min="1"
        :max="gameConfig.max"
        @keyup.enter="addChosenNumber"
        placeholder="Escolher número"
        aria-label="Número para adicionar"
      />
      <button class="add-btn" @click="addChosenNumber">Adicionar número</button>
      <button class="draw-btn" @click="drawRandomNumber" :disabled="availableNumbers.length === 0">
        Sortear número
      </button>
      <button class="tombola-btn" @click="toggleAuto" :disabled="!autoRunning && availableNumbers.length === 0">
        {{ autoRunning ? 'Parar automático' : 'Modo automático' }}
      </button>
    </div>
    </div>
  </div>
</template>

<style>
#app {
  display: flex;
  flex-direction: column;
  min-height: 100vh;
  background-image: url('../public/bg.jpeg');
  background-size: cover;
  background-repeat: no-repeat;
  background-position: center center;
}

.header {
  min-height: 18vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
  text-shadow: 1px 1px 3px #000;
}

.game-selector {
  display: flex;
  align-items: center;
  gap: .5rem;
  margin-bottom: .5rem;
  font-size: 1rem;
}

.game-selector select {
  padding: .35rem;
  border-radius: 6px;
}

.header strong {
  font-size: 3rem;
}

.bingo-grid {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(5, minmax(0, 1fr));
  margin: 1rem;
}

.tambola-grid {
  flex: 1;
  display: grid;
  grid-template-columns: repeat(9, minmax(0, 1fr));
  grid-template-rows: repeat(10, minmax(0, 1fr));
  margin: 1rem;
}

.numbers h1 {
  font-size: clamp(1.5rem, 5vh, 3rem);
  text-align: center;
}

.numbers {
  display: flex;
  flex-direction: column;
  min-height: 0;
  align-items: center;
}

.numbers .number {
  flex: 1;
  width: 100%;
}

.add-btn, .restart-btn, .draw-btn, .tombola-btn {
  border-radius: 10px;
  min-height: 2.5rem;
  padding: .3rem .6rem;
  cursor: pointer;
}
.add-btn {
  background-color: rgba(16, 141, 22, 0.555);
}
.restart-btn{
  background-color: rgba(255, 0, 0, 0.314);
}
.draw-btn {
  background-color: rgba(255, 183, 0, 0.85);
}
.tombola-btn {
  background-color: rgba(52, 152, 219, 0.85);
}
button:disabled {
  cursor: not-allowed;
  opacity: .6;
}

.numbers {
  display: flex;
  justify-content: center;
  height: 15px;
  align-items: center;
}

.footer{
  display: flex;
  padding: .5rem;
  justify-content: space-between;
  align-items: center;
  gap: .5rem;
}
.draw-controls {
  display: flex;
  justify-content: flex-end;
  align-items: center;
  flex-wrap: wrap;
  gap: .3rem;
}
input {
  width: 9rem;
  min-height: 2rem;
  box-sizing: border-box;
}

.number {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 0;
  font-size: clamp(.7rem, 3vw, 2rem);
  text-align: center;
  background-color: #ffb700d7;
  border: 1px solid #fff;
}

.last-number {
  background-color: #ff00005b;
}

@media (max-width: 600px) {
  .footer {
    align-items: stretch;
    flex-direction: column;
  }

  .draw-controls {
    justify-content: center;
  }

  .draw-controls input {
    flex: 1 1 100%;
  }

  .bingo-grid {
    margin: .5rem;
  }

  .tambola-grid {
    margin: .5rem;
  }

  .numbers h1 {
    font-size: 1.5rem;
  }
}
</style>
