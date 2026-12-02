<script lang="ts">
  import { Share } from "@lucide/svelte";
  import { slide } from "svelte/transition";
  import Button from "./button.svelte";

  let open = $state(false);
</script>

<Button class="my-2" onclick={() => (open = !open)}>
  <Share size={16} />
  Share
</Button>

{#if open}
  <img
    transition:slide
    class="mt-4 rounded-xl"
    src="/qr-code.png"
    alt="qr-code"
  />
{/if}
