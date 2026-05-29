<script setup>
import { ref } from 'vue'

import Titulo from './components/Titulo.vue';
import CardAluno from './components/CardAluno.vue';
import Contador from './components/Contador.vue';

import Atividade1 from './components/Atividade1.vue';
import Atividade2 from './components/Atividade2.vue';
import Atividade3 from './components/Atividade3.vue';

function mostrarAlerta(valor){
  alert(`O contador já chegou em ${valor}`)
}

const statusDoTrator = ref(false)

function alertarCaminhao(mensagem) {
  alert(mensagem)
}

function gerenciarTrator() {
  statusDoTrator.value = !statusDoTrator.value
}
</script>

<template>
  <div>
    <Titulo />

    <Contador @limite="mostrarAlerta"/>

    <CardAluno nome="Maria" curso="Enenharia de agronomia"/>
    <CardAluno nome="Joberson" curso="Computaria"/>

    <hr style="margin: 30px 0; border: 1px dashed #ccc;" />
    <h2 style="font-family: Arial, sans-serif; color: #333;">Novas Atividades Criativas:</h2>

    <Atividade1 produtor="Matheus Agrônomo" :hectares="150" />

    <Atividade2 @caminhaoCheio="alertarCaminhao" />

    <Atividade3 :tratorLigado="statusDoTrator" @alternarMotor="gerenciarTrator" />
  </div>
</template>

<style scoped></style>