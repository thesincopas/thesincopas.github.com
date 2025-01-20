<script lang="ts">
  type Props = {
    title: string;
    items: string[];
  };
  const { title, items }: Props = $props();
</script>

<div>
  <div class="text-lg">{title}</div>
  <div class="ml-6">
    {#each items as item}
      <div class="text-sm">{item}</div>
    {/each}
  </div>
</div>

<style>
</style>
