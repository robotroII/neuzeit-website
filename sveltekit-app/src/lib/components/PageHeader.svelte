<header 
  bind:this={header} 
  class="page-header w-full py-4 xl:py-0 fixed top-0 left-0 right-0 z-50 transition-transform duration-300 ease-smooth motion-reduce:transition-none {className}"
  class:translate-y-0={headerVisible}
  class:-translate-y-full={!headerVisible}
>
  <div class="page-header--background absolute top-0 right-0 w-full h-full backdrop-blur-md bg-page-background/80 transparency-reduce:backdrop-blur-none transparency-reduce:bg-page-background"></div>
  <div class="container-fluid-xl flex items-center relative z-10">
    <div class="grow-0 shrink-0 ms-8 sm:ms-10">
      <a href={`/${locale}`} aria-label="Home">
        <NeuzeitLogo
          id="header-logo"
          withText
          colors={themeData}
        />
      </a>
    </div>

    {#if page.data && page.data.nav}
      <div
        id="navbar-default"
        class="grow xl:flex
          absolute xl:static top-[100%] xl:top-auto right-0 xl:right-auto
          mt-4 xl:mt-0 pb-8 xl:pb-0
          {expanded ? '[clip-path:inset(0_0_0_0)]' : '[clip-path:inset(0_0_0_100%)]'} xl:[clip-path:none]
          transition-[clip-path] ease-smooth duration-300 motion-reduce:transition-none
          bg-page-background/80 xl:bg-transparent
          backdrop-blur-md xl:backdrop-blur-none
          max-xl:transparency-reduce:bg-page-background max-xl:transparency-reduce:backdrop-blur-none
        "
        >
        <div class="w-screen sm:w-auto min-w-[20rem] xl:min-w-auto h-screen xl:h-auto
          flex flex-col xl:flex-row xl:grow items-end xl:items-center gap-4 xl:gap-0
          px-8 sm:px-10 py-8 xl:py-0
        ">
          <div class="xl:flex xl:grow xl:h-24 mb-4 xl:mb-0">
            <Navigation
              nav={mainNavItems}
              class="flex-col lg:flex-row ms-12 2xl:mx-auto mb-12 xl:mb-0"
              ulClass="navigation flex-col xl:flex-row xl:gap-6 2xl:gap-8 xl:items-center"
              liClass="xl:place-items-center"
              aClass="uppercase text-end xl:text-start xl:text-sm 2xl:text-base font-bold"
              bind:selectedItem={selectedSlug}
            />
            <div
              class="
                cases-navigation-container
                {selectedSlug.includes('cases') ? 'xl:[clip-path:inset(0_0_0_0)]' : 'xl:[clip-path:inset(0_0_100%_0)]'}
                xl:absolute xl:left-0 xl:w-full xl:top-full
                transition-[clip-path] ease-smooth duration-300 motion-reduce:transition-none
                xl:backdrop-blur-md xl:bg-page-background/80
                xl:transparency-reduce:bg-page-background xl:transparency-reduce:backdrop-blur-none
                box-shadow-xl
                "
              >
              <div class="container-xl xl:flex xl:justify-end xl:py-12">
                <Navigation
                  nav={casesNavItems}
                  class="mx-auto flex-col xl:flex-row mb-8 xl:mb-0"
                  ulClass="navigation flex-col xl:flex-row xl:gap-6 xl:items-center xl:gap-8"
                  liClass="xl:place-items-center"
                  aClass="uppercase text-end xl:text-start xl:text-sm 2xl:text-base font-bold font-bold"
                />
              </div>
            </div>
          </div>
          <div class="shrink flex ms-auto xl:tw-light-mode mt-12 xl:mt-0">
            <div class="page-header--background absolute top-0 right-0 min-h-24 hidden xl:block translate-x-6">
              <svg x="0" y="0" width="200" height="96" viewBox="0, 0, 200, 96">
                <path d="M88.712,96 C36.568,96 0,48.904 0,9.615 L0,0 L200,0 L200,96 L88.712,96 z" fill="#FFFFFF"/>
              </svg>
            </div>
            <div class="lg:tw-light-mode" data-tw-theme="light">
              <Navigation
                class="relative z-1"
                nav={metaNavItems}
                ulClass="navigation flex-col xl:flex-row xl:items-center xl:gap-6 xl:gap-8"
                liClass="xl:place-items-center"
                aClass="uppercase text-end xl:text-start text-white xl:text-black xl:text-sm 2xl:text-base font-bold"
              />
            </div>
          </div>
        </div>
      </div>
    {/if}

    <div class="flex xl:hidden items-center ms-auto me-[22px] sm:me-[30px]">
      <button
        data-collapse-toggle="navbar-default"
        type="button"
        class="relative before:absolute before:-inset-1 inline-flex items-center p-0 w-10 h-10 justify-center text-sm text-body-text xl:hidden transition-transform duration-200 ease-out active:scale-90 active:opacity-100 active:duration-75"
        aria-controls="navbar-default"
        aria-expanded={expanded}
        onclick={() => {expanded = !expanded; }}
        >
        <span class="sr-only">Open main menu</span>
        <svg class="w-5 h-5" aria-hidden="true" xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 17 14">
          <path stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M1 1h15M1 7h15M1 13h15"/>
        </svg>
      </button>
    </div>
  </div>
</header>

<!--
before:content-[''] before:absolute before:top-0 before:left-[100%] before:w-full before:h-full before:bg-gradient-to-b before:from-[#fff] before:to-[#fff]
-->
<script lang="ts">
  import NeuzeitLogo from '$lib/components/NeuzeitLogo.svelte';
  import Navigation from '$lib/components/Navigation.svelte';
  
	import { page } from '$app/state';
	import { onMount } from 'svelte';
  import { getLocale, baseLocale } from '$lib/paraglide/runtime.js';

  import { useScrollDirection } from '$lib/utils/useScrollDirection.svelte';

  let {
    class: className = '',
  } = $props();

	const pageData = $derived(page.data.pageData?.data);
  const themeData = $derived(pageData && pageData.theme);

  let header = $state<HTMLElement>();
  let expanded = $state(false);

  let selectedSlug = $state<string>('');

  const locale = $derived(page.url.pathname && getLocale());

  // Initialize scroll direction tracking
  const scroll = useScrollDirection({ threshold: 10 });
  // Keep the close button reachable while the mobile menu is open
  const headerVisible = $derived(scroll.visible || expanded);

  const mainNavItems = $derived({
    ...page?.data?.nav?.main,
    items: page?.data?.nav?.main?.items.map((item: any) => ({ ...item, slug: item.slug === 'start' ? '' : item.slug })), 
  });
  const metaNavItems = $derived({
    ...page?.data?.nav?.meta,
    // items: page?.data?.nav?.meta?.items.filter(item => !['cases'].includes(item.slug))
  });
  const casesNavItems = $derived({
    ...page?.data?.nav?.cases,
    items: page?.data?.nav?.cases?.items.map((item: any) => ({ ...item, slug: `cases/${item.slug}` })),
  });

  onMount(() => {
    header?.querySelectorAll('a:link').forEach((link) => {
      link.addEventListener('click', () => {
        expanded = false;
      });
    });

    // Close cases navigation on scroll
    const handleScroll = () => {
      if (selectedSlug.includes('cases')) {
        selectedSlug = '';
      }
    };

    window.addEventListener('scroll', handleScroll, { passive: true });

    return () => {
      window.removeEventListener('scroll', handleScroll);
    };
  });
</script>

<style lang="postcss">
  /* #navbar-default {
    clip-path: inset(0 100% 0 0);
  } */
</style>