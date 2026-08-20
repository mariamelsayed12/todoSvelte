<script lang="ts">
  import { Check, Circle, Pencil, Trash2, X } from 'lucide-svelte';
  import { createEventDispatcher } from 'svelte';
  import type { Itodos } from '../../interface';

  const dispatch = createEventDispatcher();

  export let todo: Itodos;
  export let activeEditTodo: Itodos | null = null;

  let editText = todo?.text ?? '';
  $: isEditing = activeEditTodo?.id === todo?.id;

  // Sync editText when editing starts
  $: if (isEditing) {
    editText = todo.text;
  }

  const handleToggle = () => {
    dispatch('toggleTodo', todo.id);
  };

  const handleDelete = () => {
    dispatch('deleteTodo', todo?.id);
  };

  const handleStartEdit = () => {
    dispatch('editTodo', todo);
  };

  const handleSaveEdit = () => {
    if (editText.trim() !== '') {
      dispatch('saveEdit', { id: todo.id, text: editText.trim() });
    }
  };

  const handleCancelEdit = () => {
    dispatch('cancelEdit');
  };
</script>

<div class="todos-todo" class:completed={todo?.completed}>
  <!-- Checkbox button to toggle completed status -->
  <button
    type="button"
    class="todos_todo_checkbox"
    on:click={handleToggle}
    title={todo?.completed ? 'Mark as incomplete' : 'Mark as completed'}
    aria-label={todo?.completed ? 'Mark as incomplete' : 'Mark as completed'}
  >
    {#if todo?.completed}
      <Check size={14} strokeWidth={3} />
    {:else}
      <Circle size={14} />
    {/if}
  </button>

  <!-- Main Content or Edit Form -->
  <div class="todos_todo_content">
    {#if isEditing}
      <form class="todos_todo_edit_form" on:submit|preventDefault={handleSaveEdit}>
        <input
          type="text"
          bind:value={editText}
          class="todos_todo_edit_input"
        />
        <button type="submit" class="btn-sm-primary">Save</button>
        <button type="button" class="btn-sm-cancel" on:click={handleCancelEdit}>
          Cancel
        </button>
      </form>
    {:else}
      <div class="todos_todo_text">{todo?.text ?? 'Todo'}</div>
    {/if}
  </div>

  <!-- Action Controls -->
  {#if !isEditing}
    <div class="todos_todo_cta">
      <button
        type="button"
        class="btn-icon btn-icon-edit"
        on:click={handleStartEdit}
        title="Edit task"
        aria-label="Edit task"
      >
        <Pencil size={16} />
      </button>
      <button
        type="button"
        class="btn-icon btn-icon-delete"
        on:click={handleDelete}
        title="Delete task"
        aria-label="Delete task"
      >
        <Trash2 size={16} />
      </button>
    </div>
  {/if}
</div>