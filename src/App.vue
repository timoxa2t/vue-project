<script setup lang="ts">
import { type Todo } from './data/todos.js'
import StatusFilter from './components/StatusFilter.vue'
import TodoItem from './components/TodoItem.vue'
import { computed, onBeforeMount, ref, watch } from 'vue'

const todos = ref<Todo[]>([])
onBeforeMount(() => {
  try {
    todos.value = JSON.parse(localStorage.getItem('todos') || '[]')
  } catch (error) {
    console.error(error)
  }
})

const title = ref<string>('')
const errorMessage = ref<string>('')
const activeTodos = computed(() => todos.value.filter(({ completed }) => !completed))
const status = ref<'all' | 'active' | 'completed'>('all')
const visibleTodos = computed(() => {
  if (status.value === 'completed') {
    return todos.value.filter(({ completed }) => completed)
  }

  if (status.value === 'active') {
    return todos.value.filter(({ completed }) => !completed)
  }

  return todos.value
})

console.log(todos.value)

watch(
  todos,
  (newTodos) => {
    localStorage.setItem('todos', JSON.stringify(newTodos))
  },
  { deep: true },
)

function addTodo() {
  if (!title.value.trim()) {
    errorMessage.value = 'Title should not be empty'

    return
  }

  todos.value.push({
    id: Date.now(),
    title: title.value,
    completed: false,
  })

  title.value = ''
  errorMessage.value = ''
}
</script>

<template>
  <div class="todoapp">
    <h1 class="todoapp__title">todos</h1>

    <div class="todoapp__content">
      <header class="todoapp__header">
        <button
          v-if="todos.length > 0"
          type="button"
          class="todoapp__toggle-all active"
          data-cy="ToggleAllButton"
          :class="{ active: activeTodos.length === 0 }"
          @click="todos.forEach((todo) => (todo.completed = activeTodos.length !== 0))"
        ></button>

        <form @submit.prevent="addTodo">
          <input
            data-cy="NewTodoField"
            type="text"
            class="todoapp__new-todo"
            placeholder="What needs to be done?"
            v-model="title"
          />
        </form>
      </header>

      <TransitionGroup tag="section" name="todolist" class="todoapp__main" v-if="todos.length > 0">
        <TodoItem
          v-for="todo in visibleTodos"
          :key="todo.id"
          :todo="todo"
          @delete="todos.splice(todos.indexOf(todo), 1)"
          @update="todos[todos.indexOf(todo)] = $event"
        />
      </TransitionGroup>

      <footer class="todoapp__footer" data-cy="Footer">
        <span class="todo-count" data-cy="TodosCounter"> {{ activeTodos.length }} items left </span>

        <StatusFilter v-model="status" />

        <button
          type="button"
          class="todoapp__clear-completed"
          data-cy="ClearCompletedButton"
          :disabled="activeTodos.length === todos.length"
          @click="todos = activeTodos"
        >
          Clear completed
        </button>
      </footer>
    </div>

    <div
      data-cy="ErrorNotification"
      class="notification is-danger is-light has-text-weight-normal"
      v-if="errorMessage"
    >
      <button
        data-cy="HideErrorButton"
        type="button"
        class="delete"
        @click="errorMessage = ''"
      ></button>
      {{ errorMessage }}
    </div>
  </div>
</template>

<style scoped>
.todolist-enter-active,
.todolist-leave-active {
  max-height: 60px;
  transition: all 0.5s ease;
}
.todolist-enter-from,
.todolist-leave-to {
  opacity: 0;
  max-height: 0;
  transform: scaleY(0);
}
</style>
