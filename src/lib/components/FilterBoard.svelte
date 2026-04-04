<script lang="ts">
  import DropdownItems from "./DropdownItems.svelte";
  import type { LevelType, TimerType } from "$lib/data/type";
  import type { AnyDataTag } from "@tanstack/react-query";

  let openLevelDropdown = $state(false);
  let openTimerDropdown = $state(false);

  let {
    timer = $bindable(),
    level = $bindable(),
    selectedLevel = $bindable(),
    selectedTime = $bindable(),
    numericTime = $bindable(),
    wpm = $bindable(),
    accuracy = $bindable(),
    min = $bindable(),
    sec = $bindable(),
    codeSelect = $bindable(),
    randomPassage,
  }: {
    level?: LevelType[];
    timer?: TimerType[];
    selectedLevel?: string;
    selectedTime?: string;
    numericTime?: number;
    wpm: number;
    accuracy: number;
    min: number;
    sec: number;
    codeSelect: boolean;
    randomPassage: any;
  } = $props();
</script>

<div
  class="lg:px-10 p-3 space-y-3 bg-black lg:flex lg:justify-between lg:pt-10"
>
  <div class=" text-center grid grid-cols-3 text-gray-700 text-lg gap-4">
    <div class="lg:flex lg:gap-2 lg:justify-center">
      WPM:
      <div
        class="text-xl {wpm >= 80
          ? 'text-green-500'
          : wpm >= 50
            ? 'text-yellow-300'
            : wpm >= 30
              ? 'text-red-500'
              : wpm >= 0
                ? 'text-white'
                : ''} "
      >
        {wpm}
      </div>
    </div>
    <div class="border-x border-gray-700 lg:flex lg:gap-2 lg:px-4">
      Accuracy:
      <div
        class="text-xl {accuracy >= 97
          ? 'text-green-500'
          : accuracy >= 95
            ? 'text-yellow-300'
            : accuracy >= 90
              ? 'text-red-500'
              : accuracy <= 89
                ? 'text-white'
                : ''}"
      >
        {accuracy}%
      </div>
    </div>
    <div class="lg:flex lg:gap-2">
      Time:
      <div class="text-xl text-white">
        {!numericTime
          ? "00:00"
          : (min < 10 ? "0" + min : min) + ":" + (sec < 10 ? "0" + sec : sec)}
      </div>
    </div>
  </div>
  <!--right-->
  <div class="hidden lg:flex lg:gap-4">
    <div class="border-r text-gray-500 border-gray-700 gap-2 pr-3 flex">
      Difficulty:
      {#each level as lvl}
        <div class="gap-2 flex">
          <button
            onclick={() => {
              selectedLevel = lvl.value;
              randomPassage();
            }}
            class="{lvl.value == selectedLevel
              ? 'border-blue-500 text-blue-500'
              : 'border-gray-500 text-white'} hover:border-blue-500 hover:text-blue-500 border font-light rounded-md px-2"
          >
            {lvl.name}
          </button>
        </div>
      {/each}
    </div>
    <div class="border-r text-gray-500 border-gray-700 gap-2 flex">
      Mode:
      {#each timer as time}
        <div class="gap-2 flex">
          <button
            onclick={() => (selectedTime = time.value)}
            class="{time.value == selectedTime
              ? 'border-blue-500 text-blue-500'
              : ' border-gray-500 text-white'} hover:text-blue-500 hover:border-blue-500 border font-light rounded-md px-2"
          >
            {time.name}
          </button>
        </div>
      {/each}
    </div>
  </div>
  <div class="lg:hidden grid grid-cols-2 gap-3 border-b border-gray-700 pb-4">
    <button
      class="relative border py-1 rounded-lg border-gray-700 text-center text-white text-md"
      onclick={() => {}}
      >Code
    </button>

    <button
      class="relative border py-1 rounded-lg border-gray-700 text-center text-white text-md"
      onclick={() => {
        openLevelDropdown = !openLevelDropdown;
      }}
      >{selectedLevel
        ? selectedLevel.charAt(0).toUpperCase() + selectedLevel.slice(1)
        : "Level"}
    </button>
    <DropdownItems bind:openLevelDropdown bind:level bind:selectedLevel />

    <button
      onclick={() => {
        openTimerDropdown = !openTimerDropdown;
      }}
      class="border py-1 rounded-lg border-gray-700 text-center text-white text-md"
    >
      Timed {selectedTime ? "(" + selectedTime + ")" : ""}
    </button><DropdownItems
      bind:openTimerDropdown
      bind:timer
      bind:selectedTime
    />
  </div>
</div>
