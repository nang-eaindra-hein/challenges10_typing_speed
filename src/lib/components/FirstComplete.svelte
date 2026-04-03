<script lang="ts">
  import { fade } from "svelte/transition";
  import Card from "./Card.svelte";
  let {
    firstCompleteModal = $bindable(),
    landingPageModal = $bindable(),
    wpm = $bindable(),
    accuracy = $bindable(),
    correctChars = $bindable(),
    wrongChars = $bindable(),
    restart,
    timeOutTyping,
  }: {
    firstCompleteModal: boolean;
    landingPageModal: boolean;
    wpm: number;
    accuracy: number;
    correctChars: number;
    wrongChars: number;
    restart: any;
    timeOutTyping: any;
  } = $props();
</script>

<div class="bg-black w-full h-screen flex flex-col items-center relative">
  <img
    src="/assets/images/icon-completed.png"
    alt="complete icon"
    class="w-15 h-15 mt-10 duration-500 transition-all shadow-green-400 shadow-2xl rounded-full"
  />
  <h1
    class="text-xl lg:text-4xl text-white text-center font-semibold mt-5 mb-2 tracking-wider"
  >
    Baseline Established!
  </h1>
  <p class="text-gray-600 text-sm mx-4 text-center">
    You've set the bar. Now the real challenge begins--time to beat it.
  </p>
  <div
    class="space-y-4 pb-10 w-full px-4 pt-5 lg:space-y-0 lg:flex lg:gap-4 lg:items-center lg:w-110 lg:pt-10"
  >
    <Card title="WPM" result={wpm} />
    <Card title="Accuracy" result={accuracy} percentage variant="red" />
    <Card
      title="Characters"
      result={correctChars}
      variant="green"
      mixResult={wrongChars}
    />
  </div>
  <button
    onclick={() => {
      firstCompleteModal = false;
      landingPageModal = true;

      restart();
    }}
    class="bg-white rounded-2xl text-center p-3 font-semibold hover:bg-gray-200 text-black flex gap-2"
    >Beat This Score <span class="icon-restart"></span></button
  >
  <img
    in:fade={{ duration: 400 }}
    src="assets/images/pattern-star-2.png"
    alt="star2 icon"
    class="w-10 h-10 absolute top-20 left-5"
  />
  <img
    in:fade={{ duration: 400 }}
    src="assets/images/pattern-star-1.png"
    alt="star1 icon"
    class="w-15 h-15 absolute bottom-50 right-5"
  />
</div>
