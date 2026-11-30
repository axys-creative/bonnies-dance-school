<script lang="ts">
	import HeroAbout from '$lib/sections/hero-about.svelte';
	import CardsThree from '$lib/sections/cards-three.svelte';
	import Faq from '$lib/sections/faq.svelte';
	import hero from '$lib/content/page_contact/hero-about.json';
	import cards from '$lib/content/page_contact/cards-three.json';
	import faq from '$lib/content/page_contact/faq.json';
</script>

{#if hero.show}
	<HeroAbout id="hero" {...hero} />
{/if}
{#if cards.show}
	<CardsThree id="contact-cards" {...cards} />
{/if}
{#if faq.show}
	<Faq id="faq" {...faq} />
{/if}
