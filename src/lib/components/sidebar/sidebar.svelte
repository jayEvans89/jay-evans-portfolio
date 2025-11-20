<script lang="ts">
	let { children } = $props();
</script>

<aside class="sidebar">
	{@render children()}
</aside>

<style lang="scss">
	.sidebar {
		width: 80%;

		@media (min-width: 961px) {
			border-right: 1px solid var(--border-color);
			flex-basis: 18%;
			height: 100%;
		}

		@media (min-width: 1100px) {
			flex-basis: 25%;
		}
	}
</style>
