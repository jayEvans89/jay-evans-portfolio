<script lang="ts">
	import type { Snippet } from 'svelte';
	import PanelSectionToggle from './panel-section-toggle/panel-section-toggle.svelte';

	interface Props {
		children: Snippet<[string]>;
		title: string;
		active?: boolean;
	}

	let { children, title, active }: Props = $props();

	let isActive = $state(active);
</script>

<div class="panel-section">
  <PanelSectionToggle {title} active={isActive} />
	<div class="panel-section__content">
		{@render children('')}
	</div>
</div>

<style lang="scss">
	.panel-section {
		width: 100%;

		@media (min-width: 961px) {
			flex-basis: 82%;
			height: 100%;
		}

    &__content {

    }
	}
</style>
