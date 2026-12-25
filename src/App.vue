<script setup>

import {computed, onUnmounted, reactive, ref} from 'vue';
 

const numbers = reactive(Array(75).fill(null));
const numberInput = ref('');
const lastNumber = ref(null);
const tombolaRunning = ref(false);
let tombolaTimer = null;
const grid = computed(() => {
  
  return {
    B: numbers.slice(0, 15),
    I: numbers.slice(15, 30),
    N: numbers.slice(30, 45),
    G: numbers.slice(45, 60),
    O: numbers.slice(60, 75)
  };
});
const availableNumbers = computed(() => numbers
  .map((number, index) => number === null ? index + 1 : null)
  .filter(number => number !== null));

const adicionar = () => {
  const num = parseInt(numberInput.value);
  if (isNaN(num) || num < 1 || num > 75) {
    alert('Por favor, insira um número válido entre 1 e 75.');
    numberInput.value = '';
    return;
  }
  if (numbers[num - 1] !== null) {
    alert('Este número já foi sorteado.');
    numberInput.value = '';
    return;
  }
  numbers[num - 1] = num;
  lastNumber.value = num;
  if (availableNumbers.value.length === 0) pararTombola();

  numberInput.value = '';
};

const sortear = () => {
  if (availableNumbers.value.length === 0) {
    pararTombola();
    return;
  }

  const index = Math.floor(Math.random() * availableNumbers.value.length);
  const number = availableNumbers.value[index];
  numbers[number - 1] = number;
  lastNumber.value = number;

  if (availableNumbers.value.length === 0) {
    pararTombola();
  }
};

const pararTombola = () => {
  if (tombolaTimer !== null) {
    clearInterval(tombolaTimer);
    tombolaTimer = null;
  }
  tombolaRunning.value = false;
};

const alternarTombola = () => {
  if (tombolaRunning.value) {
    pararTombola();
    return;
  }
  if (availableNumbers.value.length === 0) return;

  tombolaRunning.value = true;
  sortear();
  if (tombolaRunning.value) {
    tombolaTimer = setInterval(sortear, 2000);
  }
};

const restart  = () =>{
  if (confirm('deseja reiniciar?', 'Sim', 'Não')){
    pararTombola();
    numbers.fill(null);
    lastNumber.value = null;
    numberInput.value = '';
  }
}

onUnmounted(pararTombola);
</script>

<template>
  <div id="app">
    <div class="header" aria-live="polite">
      <template v-if="lastNumber !== null">
        <span>Último número</span>
        <strong>{{ lastNumber }}</strong>
      </template>
    </div>
    <div class="grid">
    <div class="numbers">
      <h1>B</h1>
      <div class="number" v-for="(n, index) in grid.B" :key="index" :class="{ 'last-number': lastNumber !== null && n === lastNumber }">
        {{ n }}
      </div>
    </div>
    <div class="numbers">
      <h1>I</h1>
      <div class="number" v-for="(n, index) in grid.I" :key="index" :class="{ 'last-number': lastNumber !== null && n === lastNumber }">
        {{ n }}
      </div>
    </div>
    <div class="numbers">
    <h1>N</h1>
    <div class="number" v-for="(n, index) in grid.N" :key="index" :class="{ 'last-number': lastNumber !== null && n === lastNumber }">
      {{ n }}
    </div>
    </div>
    <div class="numbers">
    <h1>G</h1>
    <div class="number" v-for="(n, index) in grid.G" :key="index" :class="{ 'last-number': lastNumber !== null && n === lastNumber }">
      {{ n }}
    </div>
    </div>
    <div class="numbers">
    <h1>O</h1>
    <div class="number" v-for="(n, index) in grid.O" :key="index" :class="{ 'last-number': lastNumber !== null && n === lastNumber }">
      {{ n }}
    </div>
    </div>
  </div>
  
  <div class="footer">
    <button class="restart-btn" @click="restart">Reiniciar</button>
    <div class="draw-controls">
      <input type="number" min="1" max="75" v-model="numberInput" @keyup.enter="adicionar" placeholder="Próximo número" />
      <button class="add-btn" @click="adicionar">Adicionar</button>
      <button class="draw-btn" @click="sortear" :disabled="availableNumbers.length === 0">Sortear número</button>
      <button class="tombola-btn" @click="alternarTombola" :disabled="!tombolaRunning && availableNumbers.length === 0">
        {{ tombolaRunning ? 'Parar tômbola' : 'Rodar tômbola' }}
      </button>
    </div>
  </div>
  </div>
</template>

<style>
#app {
  display: flex;
  flex-direction: column;

  background-image: url('../public/bg.jpeg');
   background-size:     cover;                      /* <------ */
    background-repeat:   no-repeat;
    background-position: center center;
  height: 100vh;
}
.grid{
  margin: 1rem;
  display: flex;
  flex-direction: column;
  flex-grow: 1;
  height: 100%;
  justify-content: space-around;

}
.header{
  height: 18vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  color: #fff;
  font-size: 1.2rem;
  text-shadow: 1px 1px 3px #000;
}
.header strong {
  font-size: 3rem;
}
.numbers h1 {
  font-size: 5vh;
  width: 4vw;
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
  padding: .2rem;
  margin-bottom: 2px;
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
  flex: 1 0 ;
  align-items: center;  
  justify-content: center;
  font-size: 5vw;
  text-align: center;
  
  background-color: #ffb700d7;
  border: 1px solid #fff;
  box-sizing:border-box
}
.last-number{
  background-color: #ff00005b;
}
@media (max-width: 600px) {
  .footer {
    align-items: flex-end;
  }
  .draw-controls {
    max-width: 75%;
  }
  .draw-controls input {
    width: 100%;
  }
}
</style>
