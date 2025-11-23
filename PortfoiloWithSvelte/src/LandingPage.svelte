<script lang="ts">
  // @ts-nocheck
  import BackgroundRippleEffect from '../src/lib/components/BackgroundRipple.svelte';
  import Navbar from './Navbar.svelte';
  import { Motion } from 'svelte-motion';
  import gsap from 'gsap';
  import SplitType from 'split-type';
  import { onMount } from 'svelte';
  import ScrollTrigger from 'gsap/ScrollTrigger';
  gsap.registerPlugin(ScrollTrigger);

onMount(() => {
let typeSplit = new SplitType('[animate]', {
  types: 'lines, words, chars',
  tagName: 'span'
})

gsap.from('[animate] .char', {
  y: '110%',
  opacity: 0,
  rotationZ: '10',
  duration: 0.5,
  ease: 'power1.inOut',
  stagger: 0.1,
  
  scrollTrigger: {
    trigger: '[animate]',
    start: 'top center',
    
  }
})
});

</script>

<section class="relative w-full h-[600px] flex items-center">
  <!-- Navbar -->
  <div class="absolute top-0 left-[5%] z-20">
    <Navbar />
  </div>

  <!-- الخلفية -->
  <BackgroundRippleEffect
    rows={10}
    cols={33}
    cellSize={96}
    class="absolute inset-0 z-0"
  />

  <!-- النص يسار -->
  <div
    class="start relative z-10 text-white pointer-events-none max-w-xl ml-[6.5%] mt-[6.5%]"
  >
    <h1 animate
    class="text-4xl md:text-5xl font-bold mb-4 leading-normal">
      I'm <span class="text-[#FF8A3D]">Mohammed Emad</span>, Front-End
      Developer
    </h1>
    <p class="text-zinc-400">
      I build modern, fast, and clean web experiences using React, Next.js and
      Svelte.
    </p>
  </div>

</section>
