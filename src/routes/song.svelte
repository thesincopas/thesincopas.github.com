<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    title: string;
    children: Snippet;
  };
  const { title, children }: Props = $props();
</script>

<div>
  <div class="text-lg">{title}</div>
  <div class="ml-6 text-sm">
    {@render children()}
  </div>
</div>
