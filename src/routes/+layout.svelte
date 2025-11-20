<script lang="ts">
	import favicon from '$lib/assets/favicon.svg';
	import Footer from '$lib/components/footer/footer.svelte';
	import Header from '$lib/components/header/header.svelte';
	import NavigationTransition from '$lib/components/navigation-transition/navigation-transition.svelte';
	import '../styles/main.scss';

	let { children } = $props();
</script>

<svelte:head>
	<link rel="icon" href={favicon} />
</svelte:head>

<main>
	<div class="editor">
		<NavigationTransition />
		<Header />
		<div class="editor__content">
			{@render children()}
		</div>
		<Footer />
	</div>
</main>

<style lang="scss">
	main {
		min-height: 100vh;
		display: flex;
		flex-direction: column;
		align-items: center;
		justify-content: center;
		background: var(--main-background-color);
	}

	.editor {
		background: var(--editor-background-color);
		border: 1px solid var(--border-color);
		border-radius: 10px;
		width: 90vw;
		height: 90vh;
		display: flex;
		flex-direction: column;

		@media (min-width: 1400px) {
			width: 80vw;
		}

		&__content {
			flex: 1;
		}
	}
</style>
