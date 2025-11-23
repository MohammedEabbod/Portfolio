<script>
	function scrollToTop() {
  window.scrollTo({
    top: 0,
    behavior: 'smooth'
  });
}

</script>
<div class="contenar w-[90%] mt-10 z-10" >
<div class=" text-[#FFFFFF] gap-x-56 flex justify-between text-2xl">
<div class="start_logo text-[#FF8A3D] ">M</div>
<nav class="flex justify-center sm:gap-10 lg:gap-30 sm:mr-96 lg:mr-[1000px] list-none ">
    <li class="cursor-pointer relative group ">
        Home
        <span class="absolute left-0 bottom-0 h-0.5 w-full bg-[#FF8A3D] scale-x-0 origin-right transition-transform duration-300 group-hover:scale-x-100 group-hover:origin-left"></span>
    </li>
    <li class="cursor-pointer relative group ">
        <a href="#section" onclick={scrollToTop}>Project</a>
        <span class="absolute left-0 bottom-0 h-0.5 w-full bg-[#FF8A3D] scale-x-0 origin-right transition-transform duration-300 group-hover:scale-x-100 group-hover:origin-left"></span>
    </li>
    <li class="cursor-pointer relative group ">
        About
        <span class="absolute left-0 bottom-0 h-0.5 w-full bg-[#FF8A3D] scale-x-0 origin-right transition-transform duration-300 group-hover:scale-x-100 group-hover:origin-left"></span>
    </li>
    <li class="cursor-pointer relative group ">
        Contact
        <span class="absolute left-0 bottom-0 h-0.5 w-full bg-[#FF8A3D] scale-x-0 origin-right transition-transform duration-300 group-hover:scale-x-100 group-hover:origin-left"></span>
    </li>
</nav>
<div class="End_sideOptions cursor-pointer group">
  <svg
    xmlns="http://www.w3.org/2000/svg"
    width="45"
    height="45"
    viewBox="0 0 24 24"
    fill="none"
    class="text-white transition-colors duration-300 group-hover:text-[#FF8A3D]"
  >
    <line x1="4" y1="6" x2="20" y2="6" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
    <line x1="4" y1="12" x2="20" y2="12" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
    <line x1="4" y1="18" x2="20" y2="18" stroke="currentColor" stroke-width="2" stroke-linecap="round" />
  </svg>
</div>

</div>
</div>