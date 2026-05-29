<script setup>
    defineProps({
        produtor: String,
        hectares: Number
    })
</script>

<template>
    <div class="box-at1">
        <h3>Atividade 1: Cadastro da Propriedade</h3>
        <p><strong>Produtor Responsavel: </strong>{{ produto }}</p>
        <p><strong>Area Cultivavel: </strong>{{ hectares }}</p>
    </div>
</template>

<style scoped>
.box-at1{
    border: 1px solid #2c3e50;
    background-color: #f4f6f7;
    padding: 15px;
    border-radius: 8px;
    margin-bottom: 15px;
}
</style>
