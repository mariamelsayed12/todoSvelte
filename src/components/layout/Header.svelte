<script lang="ts">
  import { CheckSquare } from 'lucide-svelte';

  const today = new Date().toLocaleDateString('en-US', {
    weekday: 'short',
    month: 'short',
    day: 'numeric'
  });
</script>

<header class="app-header">
  <div class="header-brand">
    <div class="header-icon-wrapper">
      <CheckSquare size={24} />
    </div>
    <div class="header-text">
      <h1>TaskFlow</h1>
      <p>Organize & accomplish your day</p>
    </div>
  </div>
  <div class="header-date">
    {today}
  </div>
</header>