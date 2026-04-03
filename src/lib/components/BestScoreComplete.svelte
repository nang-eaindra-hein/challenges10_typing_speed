<script lang="ts">
  import { fade } from "svelte/transition";
  import Card from "./Card.svelte";
  let {
    bestScoreCompleteModal = $bindable(),
    landingPageModal = $bindable(),
    wpm = $bindable(),
    accuracy = $bindable(),
    correctChars = $bindable(),
    wrongChars = $bindable(),
    restart,
    timeOutTyping,
  }: {
    bestScoreCompleteModal: boolean;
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
    src="/assets/images/icon-new-pb.png"
    alt="complete icon"
    class="w-15 h-15 mt-10"
  />
  <h1
    class="text-xl lg:text-4xl text-white text-center font-semibold mt-5 mb-2 tracking-wider"
  >
    High Score Smashed!
  </h1>
  <p class="text-gray-600 text-sm mx-4 text-center">
    You're getting faster. That was incredible typing.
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
      bestScoreCompleteModal = false;
      landingPageModal = true;
      restart();
    }}
    class="bg-white rounded-2xl text-center p-3 font-semibold hover:bg-gray-200 text-black flex gap-2"
    >Beat This Score <span class="icon-restart"></span></button
  >

  <img
    in:fade={{ duration: 400 }}
    src="assets/images/pattern-confetti.png"
    alt="confetti"
    class="w-full h-50 absolute bottom-30"
  />
</div>
