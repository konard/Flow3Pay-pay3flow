<script lang="ts">
  import { page } from "$app/state";
  let { children } = $props();
</script>

<!-- Each phone scan has its own writer, even for another code on the same network. -->
{#key page.url.hash}
  {@render children()}
{/key}
