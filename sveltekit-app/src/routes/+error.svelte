<div class="container-fluid-xl px-5 sm:px-10 py-16 lg:py-32 min-h-[60vh] flex flex-col justify-center gap-6">
  <p class="text-lg">{page.status}</p>
  <h1 class="text-4xl xl:text-5xl">{notFound ? m.notFoundHeadline() : m.errorHeadline()}</h1>
  <p class="text-lg 2xl:text-2xl">{notFound ? m.notFoundText() : m.errorText()}</p>
  <Link slug="" class="link flex items-center gap-4 text-sm lg:text-lg uppercase">
    <span class="link--text">{m.backToHome()}</span>
    <span>&rightarrow;</span>
  </Link>
</div>

<script lang="ts">
  import { page } from '$app/state';
  import Link from '$lib/components/Link.svelte';
  import * as m from '$lib/paraglide/messages.js';

  const notFound = $derived(page.status === 404);
</script>
