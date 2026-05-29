<script setup>
import { ref } from 'vue'

const emit = defineEmits(['caminhaoCheio'])
const sacasColhidas = ref(0)

function colher() {
  sacasColhidas.value++
  
  if (sacasColhidas.value === 5) {
    emit('caminhaoCheio', 'Caminhão de Soja Lotado! Descarregando...')
    sacasColhidas.value = 0
  }
}
</script>

<template>
  <div class="box-at2">
    <h3>Atividade 2: Controle de Colheita</h3>
    <p>Sacas no Armazém Temporário: <strong>{{ sacasColhidas }} / 5</strong></p>
    <button @click="colher">Colher 1 Saca de Soja</button>
  </div>
</template>

<style scoped>
.box-at2 {
  border: 1px solid #27ae60;
  background-color: #e8f8f5;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 15px;
}
button {
  background-color: #27ae60;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}
</style>