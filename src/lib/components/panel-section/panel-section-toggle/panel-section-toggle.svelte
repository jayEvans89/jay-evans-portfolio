<script lang="ts">
	interface Props {
		title: string;
		active?: boolean;
		href?: string;
	}

	let { title, active, href }: Props = $props();
</script>

{#if href}
	<a class="panel-section-toggle {active ? 'panel-section-toggle--active' : ''}" {href}>
		<span class="panel-section-toggle__title">
			<svg
				class="panel-section-toggle__caret {active ? 'panel-section-toggle__caret--active' : ''}"
				width="8"
				height="4"
				viewBox="0 0 8 4"
				fill="none"
				xmlns="http://www.w3.org/2000/svg"
			>
				<path d="M4 4L0 0H8L4 4Z" fill="currentColor" />
			</svg>
			<h2 class="panel-section-toggle__title-text">{title}</h2>
		</span>
	</a>
{:else}
	<button
		class="panel-section-toggle {active ? 'panel-section-toggle--active' : ''}"
		onclick={() => (active = !active)}
	>
		<span class="panel-section-toggle__title">
			<svg
				class="panel-section-toggle__caret {active ? 'panel-section-toggle__caret--active' : ''}"
				width="8"
				height="4"
				viewBox="0 0 8 4"
				fill="none"
				xmlns="http://www.w3.org/2000/svg"
			>
				<path d="M4 4L0 0H8L4 4Z" fill="currentColor" />
			</svg>
			<h2 class="panel-section-toggle__title-text">{title}</h2>
		</span>
	</button>
{/if}

<style lang="scss">
	.panel-section-toggle {
		padding: 16px 16px;
		appearance: none;
		border: none;
		background: none;
		width: 100%;
		color: #90a1b9;
		border-bottom: 1px solid var(--border-color);
		transition: 150ms color ease-in-out;
		cursor: pointer;

		@media (min-width: 1100px) {
			padding-inline: 24px;
		}

		&--active {
			color: white;
		}

		&__title {
			display: flex;
			align-items: center;
			gap: 12px;
		}

		&__caret {
			transform: rotate(-90deg);
			transition: transform 0.2s ease-in-out;

			&--active {
				transform: rotate(0deg);
			}
		}

		&__title-text {
			font-size: 16px;
			line-height: 24px;
			font-weight: 450;
			margin: 0;
		}
	}
</style>
