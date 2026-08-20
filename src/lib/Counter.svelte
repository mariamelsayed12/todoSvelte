<script lang="ts">
  let count: number = $state(0)
  const increment = () => {
    count += 1
  }
</script>

<button type="button" class="counter" onclick={increment}>
  Count is {count}

  {#if count > 5}
    <span>That's a lot!</span>
    {:else if count >10}
    <p>hello</p>
    {:else}
    <p>Count is not too high.</p>
  {/if}
</button>
