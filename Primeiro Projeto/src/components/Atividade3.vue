<script setup>
defineProps({
  tratorLigado: Boolean
})

const emit = defineEmits(['alternarMotor'])
</script>

<template>
  <div class="box-at3">
    <h3>Atividade 3: Comando do Maquinário</h3>
    <p>Status do Motor: 
      <strong :style="{ color: tratorLigado ? 'green' : 'red' }">
        {{ tratorLigado ? 'LIGADO (TRABALHANDO)' : 'DESLIGADO' }}
      </strong>
    </p>
    <button @click="emit('alternarMotor')">
      {{ tratorLigado ? 'Desligar Trator' : 'Dar Partida no Trator' }}
    </button>
  </div>
</template>

<style scoped>
.box-at3 {
  border: 1px solid #f39c12;
  background-color: #fef9e7;
  padding: 15px;
  border-radius: 8px;
  margin-bottom: 15px;
}
button {
  background-color: #f39c12;
  color: white;
  border: none;
  padding: 8px 12px;
  border-radius: 4px;
  cursor: pointer;
}
</style>