<script lang="ts">
  import Nav from "$lib/components/Nav.svelte";
  import "../layout.css";

  let { children } = $props();
</script>

{@render children()}
