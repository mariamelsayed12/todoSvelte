<script lang="ts">
  import { CheckCircle2, ClipboardList } from 'lucide-svelte';
  import type { Itodos } from "../../interface";
  import Todo from "./Todo.svelte";

  export let todos: Itodos[] = [];
  export let activeEditTodo: Itodos | null = null;

  type FilterType = 'all' | 'active' | 'completed';
  let activeFilter: FilterType = 'all';

  $: completedCount = todos.filter(t => t.completed).length;
  $: remainingCount = todos.length - completedCount;

  $: filteredTodos = todos.filter(todo => {
    if (activeFilter === 'active') return !todo.completed;
    if (activeFilter === 'completed') return todo.completed;
    return true;
  });
</script>

<div class="todos-container">
  <!-- Controls & Filter Header -->
  {#if todos.length > 0}
    <div class="todos-controls">
      <div class="filter-tabs" role="tablist">
        <button
          type="button"
          class="filter-tab"
          class:active={activeFilter === 'all'}
          on:click={() => activeFilter = 'all'}
        >
          All ({todos.length})
        </button>
        <button
          type="button"
          class="filter-tab"
          class:active={activeFilter === 'active'}
          on:click={() => activeFilter = 'active'}
        >
          Active ({remainingCount})
        </button>
        <button
          type="button"
          class="filter-tab"
          class:active={activeFilter === 'completed'}
          on:click={() => activeFilter = 'completed'}
        >
          Completed ({completedCount})
        </button>
      </div>

      <div class="todos-stats">
        <span><strong>{completedCount}</strong> of <strong>{todos.length}</strong> completed</span>
      </div>
    </div>
  {/if}

  <!-- Task List -->
  <div class="todo-list">
    {#each filteredTodos as todo (todo.id)}
      <Todo
        {todo}
        {activeEditTodo}
        on:deleteTodo
        on:editTodo
        on:toggleTodo
        on:saveEdit
        on:cancelEdit
      />
    {:else}
      <div class="empty-state">
        <div class="empty-icon-wrapper">
          {#if activeFilter === 'completed'}
            <CheckCircle2 size={32} />
          {:else}
            <ClipboardList size={32} />
          {/if}
        </div>
        {#if todos.length === 0}
          <h3>No tasks yet</h3>
          <p>Add your first task using the input form above to get started!</p>
        {:else if activeFilter === 'active'}
          <h3>All caught up!</h3>
          <p>You have no active tasks remaining. Great job!</p>
        {:else if activeFilter === 'completed'}
          <h3>No completed tasks</h3>
          <p>Tasks you complete will appear here.</p>
        {/if}
      </div>
    {/each}
  </div>
</div>