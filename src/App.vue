<script setup>
import { ref, computed } from 'vue';

const novaTarefa = ref('');
const posAlterada = ref(-1);
const filtro = ref('');

const tarefas = ref([
  { texto: 'Seminário Pt', status: 'concluida' },
  { texto: 'Seminário Geo', status: 'pendente' },
  { texto: 'Seminário Ed Fisica', status: 'concluida' },
]);

const tarefasFiltradas = computed(() => {
  if (filtro.value.trim().length > 0) {
    return tarefas.value.filter(item => item.texto.toLowerCase().includes(filtro.value.toLowerCase()));
  }
  else {
    return tarefas.value;
  }
})

const pendentes = computed(() => tarefas.value.filter(t => t.status === 'pendente').length);
const concluidas = computed(() => tarefas.value.filter(t => t.status === 'concluida').length);


function adicionarTarefa() {
  if(posAlterada.value == -1) {
  if(novaTarefa.value.trim().length >= 5) {
    tarefas.value.push(novaTarefa.value);
  }
}
else {
    tarefas.value[posAlterada.value].texto = novaTarefa.value;
    posAlterada.value = -1;
  }
  novaTarefa.value = '';


}

function excluirTarefa(item) {
  let index = tarefas.value.findIndex((e) => e == item)
  tarefas.value.splice(index, 1);
}

function editTarefa(item) {
  posAlterada.value = tarefas.value.indexOf(item);
  novaTarefa.value = item.texto;
  
}


function marcarConcluida(tarefa) {
  tarefa.status = tarefa.status === 'concluida' ? 'pendente' : 'concluida';
}

function ordenarTarefas() {
  tarefas.value.sort((a, b) => a.texto.localeCompare(b.texto));
}


</script>

<template>
  <div class="container">
    <h1>Lista de Tarefas</h1>
    <input type="text" v-model="novaTarefa" />
    <button @click="adicionarTarefa">{{ posAlterada == -1 ? 'Adicionar' : 'Salvar' }}</button>
    <ul>
      <li v-for="tarefa in tarefasFiltradas" :key="tarefa.texto">
 <span :class="{ concluida: tarefa.status == 'concluida' }" @click="marcarConcluida(tarefa)">
          {{ tarefa.texto }}
        </span>
      <a href="#" @click.prevent="editTarefa(tarefa)">Editar</a>
        <button @click="excluirTarefa(tarefa)">X</button>
      </li>
    </ul>
     <input type="text" placeholder="Filtrar tarefas" v-model="filtro" />
    <button @click="ordenarTarefas">Ordenar (A-Z)</button>
      <p>Pendentes: {{ pendentes }} | Concluídas: {{ concluidas }}</p>

  </div>
</template>

<style scoped>
li {
  cursor: pointer;
}

.concluida {
  text-decoration: line-through;
  color: green;
}
</style>