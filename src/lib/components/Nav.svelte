<script lang="ts">
  let { bestWPM = $bindable() }: { bestWPM: number } = $props();
</script>

<div class="lg:px-10 p-3 flex justify-between bg-black">
  <button class="cursor-pointer lg:flex lg:gap-2 items-center">
    <img
      src="assets/images/logo-small.png"
      alt="logo"
      class="w-7 h-7 lg:w-15 lg:h-15"
    />
    <h1
      class="hidden lg:flex lg:flex-col tracking-widest font-semibold text-xl text-white"
    >
      Typing Speed Test
      <div class="text-xs text-gray-500 font-light lg:text-md">
        Type as fast as you can.
      </div>
    </h1>
  </button>
  <div class="flex gap-2 items-center">
    <img
      src="assets/images/icon-personal-best.png"
      alt="trophy icon"
      class="w-5 h-5"
    /><span class="text0lg text-gray-500"
      >Best: <span class="text-lg text-white">{bestWPM} WPM</span></span
    >
  </div>
</div>
