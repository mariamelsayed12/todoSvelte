<script lang="ts">
  import { Circle, Plus } from 'lucide-svelte';
  import { createEventDispatcher } from 'svelte';

  const dispatch = createEventDispatcher();
  let value = '';

  const handleAddTodo = () => {
    // Dispatch an event to add the new todo
    if (value.trim() !== '') {
      const newTodo = {
        id: Date.now(),
        text: value.trim(),
        completed: false
      };
      dispatch('addTodo', newTodo);
      value = '';
    }
  };
</script>

<div class="todos-form-card">
  <form class="todos-form-element" on:submit|preventDefault={handleAddTodo}>
    <div class="todos-form-icon">
      <Circle size={20} />
    </div>
    <input
      type="text"
      bind:value
      class="todos-form-input"
      placeholder="What needs to be done?"
    />
    <button type="submit" class="todos-form-button" disabled={value.trim() === ''}>
      <Plus size={18} />
      <span>Add</span>
    </button>
  </form>
</div>