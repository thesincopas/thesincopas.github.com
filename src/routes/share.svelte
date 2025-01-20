<script lang="ts">
  import { Share } from "lucide-svelte";
  import { slide } from "svelte/transition";

  let open = $state(false);
</script>

<button
  class="my-4 flex items-center gap-2 rounded border bg-sky-700 px-4 py-2 text-2xl transition-all hover:bg-sky-600 active:scale-95"
  onclick={() => (open = !open)}
>
  <Share />
  Share
</button>

{#if open}
  <img
    transition:slide
    class="mt-4 rounded-xl"
    src="/qr-code.png"
    alt="qr-code"
  />
{/if}
