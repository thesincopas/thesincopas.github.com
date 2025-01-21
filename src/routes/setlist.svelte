<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    children: Snippet;
  };
  const { children }: Props = $props();
</script>

<div
  class="m-4 flex w-80 min-w-80 max-w-80 flex-1 flex-col gap-4 rounded-lg border p-4"
>
  {@render children()}
</div>
