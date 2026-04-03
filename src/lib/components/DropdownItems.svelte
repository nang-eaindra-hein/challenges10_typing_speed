<script lang="ts">
  import type { LevelType, TimerType } from "$lib/data/type";

  let {
    openLevelDropdown = $bindable(),
    openTimerDropdown = $bindable(),
    level = $bindable(),
    timer = $bindable(),
    selectedLevel = $bindable(),
    selectedTime = $bindable(),
  }: {
    openLevelDropdown?: boolean;
    openTimerDropdown?: boolean;
    level?: LevelType[];
    timer?: TimerType[];
    selectedLevel?: string;
    selectedTime?: string;
  } = $props();
</script>

{#if openLevelDropdown}
  <div
    class="bg-stone-800 flex flex-col min-w-45 text-white absolute justify-start w-fit h-fit gap-2 z-50 top-43 left-5 rounded-lg"
  >
    {#each level as lvl, i}
      <div
        class="flex justify-start gap-3 border-t px-2 cursor-pointer
           {i === 0 ? 'border-t-transparent' : 'border-t-gray-600  '}
         "
      >
        <input
          type="radio"
          placeholder={lvl.name}
          value={lvl.value}
          id={lvl.id}
          bind:group={selectedLevel}
        />
        <label for={lvl.id} class="w-full py-1">{lvl.name}</label>
      </div>
    {/each}
  </div>
{/if}

{#if openTimerDropdown}
  <div
    class="bg-stone-800 flex flex-col min-w-45 text-white absolute w-fit h-fit gap-2 z-50 top-43 right-5 rounded-lg"
  >
    {#each timer as time, i}
      <div
        class="flex cursor-pointer gap-3 px-2 border-t {i === 0
          ? 'border-t-transparent'
          : 'border-t-gray-600 '}"
      >
        <input
          type="radio"
          placeholder={time.name}
          value={time.value}
          bind:group={selectedTime}
          id={time.id}
        />
        <label for={time.id} class="w-full py-1">{time.name}</label>
      </div>
    {/each}
  </div>
{/if}
