<script lang="ts">
  import type { Snippet } from "svelte";

  type Props = {
    href: string;
    children: Snippet;
  };
  const { href, children }: Props = $props();
</script>

<a
  class="my-4 flex items-center gap-2 rounded border bg-sky-700 px-4 py-2 text-2xl transition-all hover:bg-sky-600 active:scale-95"
  {href}
>
  {@render children()}
</a>
