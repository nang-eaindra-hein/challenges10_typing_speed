<script lang="ts">
  let {
    title = "",
    result,
    mixResult,
    variant,
    percentage = false,
  }: {
    title: string;
    result: any;
    mixResult?: any;
    variant?: "green" | "red" | "yellow";
    percentage?: boolean;
  } = $props();
</script>

<div
  class="w-full border border-gray-500 rounded-lg p-3 lg:py-1 lg:px-3 text-start"
>
  <h1 class="text-gray-700 text-lg">{title}</h1>
  <h2
    class="text-xl {variant === 'green'
      ? 'text-green-500'
      : variant === 'red'
        ? 'text-red-500'
        : variant === 'yellow'
          ? 'text-yellow-500'
          : 'text-white'}"
  >
    {result}{percentage ? "%" : ""}
    {#if mixResult}
      <span class="text-red-500 text-lg">/{mixResult}</span>
    {/if}
  </h2>
</div>
