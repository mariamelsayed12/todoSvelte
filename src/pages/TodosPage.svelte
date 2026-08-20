<script lang="ts">
  import Todos from "../components/todos/Todos.svelte";
  import TodosForm from "../components/todos/TodosForm.svelte";
  import type { Itodos } from "../interface";

  let todos: Itodos[] = [
    { id: 1, text: "Learn Svelte", completed: false },
    { id: 2, text: "Build a Todo App", completed: true },
    { id: 3, text: "Master SvelteKit", completed: false }
  ];

  let activeEditTodo: Itodos | null = null;

  const handleAddTodo = (event: CustomEvent<any>) => {
    const detail = event.detail;
    if (typeof detail === 'string') {
      const newTodo: Itodos = { id: Date.now(), text: detail, completed: false };
      todos = [newTodo, ...todos];
    } else if (detail && typeof detail === 'object' && detail.text) {
      todos = [detail, ...todos];
    }
  };

  const handleToggleTodo = (event: CustomEvent<number>) => {
    const todoId = event.detail;
    todos = todos.map(todo =>
      todo.id === todoId ? { ...todo, completed: !todo.completed } : todo
    );
  };

  const handleDeleteTodo = (event: CustomEvent<number>) => {
    const todoId = event.detail;
    todos = todos.filter((todo) => todo.id !== todoId);
    if (activeEditTodo?.id === todoId) {
      activeEditTodo = null;
    }
  };

  const handleEditTodo = (event: CustomEvent<Itodos>) => {
    activeEditTodo = event.detail;
  };

  const handleSaveEdit = (event: CustomEvent<{ id: number; text: string }>) => {
    const { id, text } = event.detail;
    todos = todos.map(todo => (todo.id === id ? { ...todo, text } : todo));
    activeEditTodo = null;
  };

  const handleCancelEdit = () => {
    activeEditTodo = null;
  };
</script>

<main class="todos-page">
  <div class="todos-content">
    <TodosForm on:addTodo={handleAddTodo} />
    <Todos
      {todos}
      {activeEditTodo}
      on:deleteTodo={handleDeleteTodo}
      on:editTodo={handleEditTodo}
      on:toggleTodo={handleToggleTodo}
      on:saveEdit={handleSaveEdit}
      on:cancelEdit={handleCancelEdit}
    />
  </div>
</main>