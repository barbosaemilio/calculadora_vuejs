<script setup>
import { reactive, computed } from 'vue';

const estado = reactive({
  numero1: 0,
  numero2: 0,
  operacao: 'somar',
});

const calcularResultado = computed(() => {
  const { numero1, numero2, operacao } = estado;
  const n1 = parseFloat(numero1) || 0;
  const n2 = parseFloat(numero2) || 0;

  switch (operacao) {
    case 'subtrair':
      return n1 - n2;
    case 'multiplicar':
      return n1 * n2;
    case 'dividir':
      return n2 !== 0 ? n1 / n2 : 'Divisão por zero';
    default:
      return n1 + n2;
  }
});
</script>

<template>
  <div class="container">
    <h1>Calculadora Aritmética</h1>

    <div class="calculadora">
      <input type="number" v-model="estado.numero1" placeholder="Primeiro número" />

      <select v-model="estado.operacao">
        <option value="somar">+</option>
        <option value="subtrair">-</option>
        <option value="multiplicar">x</option>
        <option value="dividir">÷</option>
      </select>

      <input type="number" v-model="estado.numero2" placeholder="Segundo número" />

      <div class="resultado">
        <p>Resultado:</p>
        <span>{{ calcularResultado }}</span>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* Estilização */
.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #000;
  /* Fundo Preto */
  color: #fff;
  /* Letras Brancas */
  font-family: sans-serif;
}

.calculadora {
  display: flex;
  flex-direction: column;
  gap: 15px;
  background-color: #1a1a1a;
  padding: 30px;
  border-radius: 8px;
  width: 300px;
}

input,
select {
  padding: 12px;
  border-radius: 4px;
  border: none;
  background-color: #333;
  /* Botão/Input Cinza */
  color: #fff;
  /* Letras Brancas */
  font-size: 1.1rem;
  outline: none;
}

input:focus,
select:focus {
  background-color: #444;
}

.resultado {
  margin-top: 20px;
  text-align: center;
  border-top: 1px solid #333;
  padding-top: 20px;
}

.resultado span {
  font-size: 2rem;
  font-weight: bold;
}
</style>