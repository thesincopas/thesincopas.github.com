<script lang="ts">
  import { cn } from "#lib/utils.ts";
  import type { Snippet } from "svelte";
  import type { HTMLAnchorAttributes } from "svelte/elements";

  type Props = HTMLAnchorAttributes & {
    children: Snippet;
    class?: string;
  };
  const { children, class: className, ...anchorProps }: Props = $props();
</script>

<a
  class={cn(
    "flex items-center gap-2 rounded-sm border bg-sky-700 px-4 py-2 transition-all hover:bg-sky-600 active:scale-95",
    className,
  )}
  {...anchorProps}
>
  {@render children()}
</a>
