<script lang="ts">
  import BestScoreComplete from "$lib/components/BestScoreComplete.svelte";
  import Complete from "$lib/components/Complete.svelte";
  import FilterBoard from "$lib/components/FilterBoard.svelte";
  import FirstComplete from "$lib/components/FirstComplete.svelte";
  import Nav from "$lib/components/Nav.svelte";
  import { easy, medium, hard } from "$lib/data/data.json";
  import type { TimerType, LevelType } from "$lib/data/type";

  let level = $state<LevelType[]>([
    {
      id: "easy",
      name: "Easy",
      value: "easy",
    },
    {
      id: "medium",
      name: "Medium",
      value: "medium",
    },
    {
      id: "hard",
      name: "Hard",
      value: "hard",
    },
  ]);

  let timer = $state<TimerType[]>([
    {
      id: "30",
      name: "30s",
      value: "30s",
    },
    {
      id: "60",
      name: "60s",
      value: "60s",
    },

    {
      id: "90",
      name: "90s",
      value: "90s",
    },
    {
      id: "passage",
      name: "Passage",
      value: "passage",
    },
  ]);

  let min = $state(0);
  let sec = $state(0);
  let landingPageModal = $state(true);
  let completeModal = $state(false);
  let firstCompleteModal = $state(false);
  let bestScoreCompleteModal = $state(false);
  let startTypingBlue = $state(false);
  let startTypingGray = $state(false);
  let selectedLevel = $state<string>("easy");
  let selectedTime = $state<string>("30s");
  let numericTime = $state<number>(30);
  let timeforCount = $state<any>();
  let passageTotalChars = $state(0);
  let roundPlayed = $state(0);
  let userPassage = $state("");
  let codeSelect = $state(false);
  let bestWPM = $state(0);
  let selectedTimeNum = $state(30);
  let typedTotalChars = $derived(userPassage.length);

  let correctChars = $derived(
    [...userPassage].filter((char, i) => char === selectedPassage.text[i])
      .length
  );

  let wrongChars = $derived(typedTotalChars - correctChars);

  let timeSpent = $derived(selectedTimeNum - numericTime);

  let wpm = $derived(
    timeSpent > 0 ? Math.round((typedTotalChars / 5 / timeSpent) * 60) : 0
  );

  let accuracy = $derived(
    typedTotalChars > 0
      ? Math.round((correctChars / typedTotalChars) * 100)
      : 100
  );

  let selectedPassage = $state({
    id: "N/A",
    text: "Passage not found.",
  });

  //random easy
  function randomPassage() {
    if (selectedLevel === "easy") {
      const random = Math.floor(Math.random() * easy.length);
      selectedPassage = easy[random];
    } else if (selectedLevel === "medium") {
      const random = Math.floor(Math.random() * medium.length);
      selectedPassage = medium[random];
    } else if (selectedLevel === "hard") {
      const random = Math.floor(Math.random() * hard.length);
      selectedPassage = hard[random];
    } else if (codeSelect) {
    }
  }

  //time check
  function pickTime() {
    if (selectedTime === "30s") {
      numericTime = selectedTimeNum = sec = 30;
    } else if (selectedTime === "60s") {
      numericTime = selectedTimeNum = 60;
      sec = 0;
      min = 1;
    } else if (selectedTime === "90s") {
      numericTime = selectedTimeNum = 90;
      sec = 30;
      min = 1;
    } else {
      numericTime = selectedTimeNum = sec = min = 0;
    }
  }

  //start
  function countdownStart() {
    //match each word
    for (let i = 0; i < userPassage.length; i++) {
      selectedPassage.text[i] === userPassage[i];
    }

    if (timeforCount) return;

    timeforCount = setInterval(() => {
      if (sec > 0 && selectedTime !== "passage") {
        sec -= 1;
      } else if (sec === 0 && min !== 0) {
        min--;
        sec = 59;
      } else if (sec === 60) {
        min = +1;
        sec = 1;
      } else if (selectedTime === "passage") {
        numericTime++;
        sec++;
      } else if (sec <= 0 && min <= 0) {
        clearInterval(timeforCount);
        timeforCount = null;
        timeOutTyping();
      }
    }, 1000);
  }

  //reset
  function restart() {
    clearInterval(timeforCount);
    userPassage = "";

    timeforCount = null;
    numericTime = 0;
    correctChars = 0;
    typedTotalChars = 0;
    passageTotalChars = 0;
    wrongChars = 0;
    wpm = 0;
    sec = 0;
    min = 0;
    accuracy = 100;

    startTypingGray = false;

    randomPassage();
  }

  //update
  function updateTypingStats() {
    correctChars = 0;

    for (let i = 0; i < userPassage.length; i++) {
      if (selectedPassage.text[i] === userPassage[i]) {
        correctChars++;
      }
    }

    typedTotalChars = userPassage.length;
    passageTotalChars = selectedPassage.text.length;
    wrongChars = typedTotalChars - correctChars;

    if (timeSpent > 0) {
      wpm = Math.round((typedTotalChars / 5 / timeSpent) * 60);
    } else {
      wpm = 0;
    }

    if (typedTotalChars > 0) {
      accuracy = Math.round((correctChars / typedTotalChars) * 100);
    } else {
      accuracy = 100;
    }
  }
  function timeOutTyping() {
    clearInterval(timeforCount);
    timeforCount = null;
    landingPageModal = false;
    roundPlayed++;
    // final update before showing modal
    updateTypingStats();

    // show results board
    if (roundPlayed > 1 && wpm > bestWPM) {
      bestScoreCompleteModal = true;
      bestWPM = wpm;
    } else if (roundPlayed <= 1) {
      firstCompleteModal = true;
      bestWPM = wpm;
    } else {
      completeModal = true;
    }
    console.log(roundPlayed);
  }

  //finish early
  function finishEarly() {
    if (userPassage.length === selectedPassage.text.length && numericTime > 0) {
      timeOutTyping();
    }
  }
</script>

<Nav bind:bestWPM />
{#if landingPageModal}
  <FilterBoard
    bind:timer
    bind:level
    bind:selectedLevel
    bind:selectedTime
    bind:numericTime
    bind:wpm
    bind:accuracy
    bind:min
    bind:sec
    bind:codeSelect
    randomPassage
  />

  <div
    class="w-full h-screen overflow-hidden relative bg-black {!startTypingBlue
      ? 'flex flex-col justify-center items-center'
      : ''} "
  >
    <!-- passage -->
    <p
      class="lg:mx-6 absolute inset-0 lg:text-4xl text-2xl font-light font-mono text-start py-6 px-10 pointer-events-none leading-relaxed wrap-break-word pointer-event-none whitespace-pre-wrap
    {!startTypingBlue
        ? 'text-gray-500 blur-xs lg:bg-white/5 opacity-90'
        : 'text-gray-300 '}"
    >
      {#each selectedPassage.text.split("") as char, i}
        <span
          class={userPassage[i] == null
            ? "text-gray-400"
            : userPassage[i] === char
              ? "text-green-500 "
              : "text-red-500 underline"}
        >
          {char}
        </span>
      {/each}
    </p>

    <!-- textarea -->
    <textarea
      bind:value={userPassage}
      oninput={() => finishEarly()}
      onclick={() => {
        pickTime();
        countdownStart();
        startTypingGray = true;
      }}
      class="absolute inset-0 p-6 text-2xl lg:text-4xl lg:mx-10 max-w-full rounded-lg max-h-95 lg:max-h-125
       font-light font-mono leading-relaxed bg-transparent
       text-transparent caret-gray-200/20 [caret-shape:block] resize-none overflow-hidden"
      spellcheck="false"
    ></textarea>

    <div
      class="{!startTypingBlue
        ? 'top-50 '
        : 'border-t border-gray-500 lg:top-130  pt-6 top-100 w-full'}   absolute z-20 space-y-3 text-center flex flex-col justify-center items-center text-white text-lg"
    >
      <!--blue btn-->
      <button
        onclick={() => {
          startTypingBlue = true;
          randomPassage();
          pickTime();
        }}
        class="{startTypingBlue
          ? 'hidden'
          : 'flex'} bg-blue-500 hover:bg-blue-400 hover:shadow-3xl hover:shadow-blue-300 transition-all duration-500 py-2 text-center rounded-xl px-4"
        >Start Typing Test</button
      >
      <!--gray btn (start game)-->
      {#if !startTypingGray}
        <button
          onclick={() => {
            startTypingGray = true;
            pickTime();
            countdownStart();
            randomPassage();
          }}
          class="{!startTypingBlue
            ? 'hidden'
            : 'flex'} bg-stone-700 hover:bg-stone-500 hover:shadow-3xl hover:shadow-blue-300 transition-all duration-500 py-2 text-center rounded-xl px-4"
          >Start Typing Test</button
        >

        <p class="tracking-widest">Or click the text and start typing</p>
      {:else}
        <button
          onclick={() => {
            startTypingGray = false;
            randomPassage();
            restart();
          }}
          class=" bg-stone-700 flex gap-2 hover:bg-stone-500 hover:shadow-3xl hover:shadow-blue-300 transition-all duration-500 py-2 text-center rounded-xl px-4"
          >Restart Test <span class="icon-restart"></span></button
        >
      {/if}
    </div>
  </div>
{/if}

{#if bestScoreCompleteModal}
  <BestScoreComplete
    bind:bestScoreCompleteModal
    bind:landingPageModal
    bind:correctChars
    bind:wrongChars
    bind:wpm
    bind:accuracy
    restart
  />
{/if}
{#if firstCompleteModal}
  <FirstComplete
    bind:firstCompleteModal
    bind:landingPageModal
    bind:correctChars
    bind:wrongChars
    bind:wpm
    bind:accuracy
    restart
  />{/if}
{#if completeModal}
  <Complete
    bind:completeModal
    bind:landingPageModal
    bind:correctChars
    bind:wrongChars
    bind:wpm
    bind:accuracy
    restart
  />
{/if}
