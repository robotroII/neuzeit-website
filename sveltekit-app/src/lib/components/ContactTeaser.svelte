<div class="contact-list-item text-center">
  <h2 class="text-sm lg:text-lg uppercase tracking-[0.04em] mb-10">{headline}</h2>
  <h3 class="text-3xl md:text-5xl lg:text-4xl xl:text-5xl tracking-[-0.015em] leading-[1.25] mb-20">{subheadline}</h3>
  <!-- <img src="{picture}" alt="avatar" class="inline-block rounded-full mb-8 max-w-24" /> -->
  <!-- <h3 class="contact-list-item-title text-4xl mb-4">{name}</h3>
  <p class="text-lg uppercase mb-16">{role}</p> -->
  <a
    href={link.externalUrl}
    role="button"
    class="btn text-lg border-gradient transition-transform duration-200 ease-out active:scale-[0.97] active:opacity-100 active:duration-75"
    target="_blank"
    rel="noopener noreferrer"
  >{@html m.getInTouch()}</a>
</div>

<script lang="ts">
	import * as m from '$lib/paraglide/messages.js';

  let { 
    headline,
    subheadline,
    link,
    name,
    picture,
    role,
    links,
    class: className = '' 
  } = $props();
</script>

<style lang="postcss">
.border-gradient {
  position: relative;
  padding: 1.5rem 3rem;
  margin: .125rem;
  display: inline-block;
  /* font-size: 30px; */
  /* border: double .125rem transparent;
  border-radius: 30px;
  background-image: linear-gradient(black, black), var(--gradient-primary);
  background-origin: border-box;
  background-clip: content-box, border-box; */
}
.border-gradient::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: 4rem;
  padding: .125rem;
  background: var(--gradient-primary);
  -webkit-mask: 
    linear-gradient(#fff 0 0) content-box, 
    linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
          mask-composite: exclude;
  pointer-events: none;
}
</style>
