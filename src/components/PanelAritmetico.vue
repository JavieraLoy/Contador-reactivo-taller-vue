<template>
    <div class="contador-card">
        <h1>{{ tituloPrincipal }}</h1>
        <h2 class="valor" :class="condicion ? 'verde' : 'rojo'">{{ contadorFormateado}}</h2>
    </div>
    <div class="acciones">
        <div class="botones">
            <button @click="incrementar">Sumar +1</button>
            <button @click="decrementar">Restar -1</button>
            <button @click="multiplicar" :disabled="contadorFormateado === 0">Multiplicar * 20</button>
            <button @click="dividir" :disabled="contadorFormateado === 0">Dividir / 2</button>
            <button class="reset" @click="resetear" :disabled="contadorFormateado === 0">Reset Contador</button>
        </div>
        <p class="estado" v-if="contadorFormateado === 0">Estado Neutro</p>
    </div>
    
     
</template>

<script setup>
import {computed, ref} from 'vue';
  let tituloPrincipal= ref('Contador Reactivo Dinámico');
  let valorContador= ref(0);
  const contadorFormateado= computed(()=> {
    return Number.isInteger(valorContador.value) ? valorContador.value : valorContador.value.toFixed(2);
  });   

  let condicion= computed(() => valorContador.value > 0);
  const incrementar= () => {
    valorContador.value++;
  };
  const decrementar= () =>{
    valorContador.value--;
  };
  const multiplicar= () =>{
    valorContador.value *= 20;
  };
  const dividir= () =>{
    valorContador.value /= 2;
  };
  const resetear= () => {
    valorContador.value = 0;
  };

</script>
<style>
body {
    font-family: 'Segoe UI', sans-serif;
    background: linear-gradient(135deg, #f5f7fa, #c3cfe2);
}

.contador-card {
    max-width: 380px;
    margin: 80px auto;
    padding: 30px;
    border-radius: 20px;
    background: white;
    text-align: center;
    box-shadow: 0 20px 40px rgba(0, 0, 0, 0.15);
}

h1 {
    margin-bottom: 20px;
    color: #333;
}

.valor {
    font-size: 4rem;
    margin: 20px 0;
    transition: color 0.3s ease, transform 0.2s ease;
}

.verde {
    color: #16a34a;
}

.rojo {
    color: #dc2626;
}

.acciones{
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 1rem;
}
.botones {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 1rem;
    width: 100%;
    max-width: 400px;
}

.estado {
    font-size: 1.2rem;
    color: #6b7280;
}

button {
    padding: 15px;
    font-size: 1.2rem;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    background: #2563eb;
    color: white;
    transition: all 0.2s ease;
}

button:hover:not(:disabled) {
    background: #1d4ed8;
    transform: translateY(-2px);
}

button:active:not(:disabled) {
    transform: scale(0.97);
}

button:disabled {
    opacity: 0.4;
    cursor: not-allowed;
}
.reset{
    background: #ef4444;
    color: white;
}
.reset:hover{
    background: #dc2626;
}
</style>