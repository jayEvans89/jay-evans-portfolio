<script lang="ts">
	import { page } from '$app/state';

	let navOpen = $state(false);

	function toggleNav() {
		navOpen = !navOpen;
	}
</script>

<header class="header">
	<div class="header__name-container">
		<p class="header__name">james-evans</p>
	</div>
	<nav class="header__nav">
		<ul class="header__nav-list {navOpen ? 'header__nav-list--open' : ''}">
			<li
				class={page.url.pathname === '/'
					? 'header__list-item header__list-item--selected'
					: 'header__list-item'}
			>
				<a href="/">_hello</a>
			</li>
			<li
				class={page.url.pathname === '/about-me'
					? 'header__list-item header__list-item--selected'
					: 'header__list-item'}
			>
				<a href="/about-me">_about-me</a>
			</li>
			<li
				class={page.url.pathname === '/projects'
					? 'header__list-item header__list-item--selected'
					: 'header__list-item'}
			>
				<a href="/projects">_projects</a>
			</li>
			<li
				class={page.url.pathname === '/cv'
					? 'header__list-item header__list-item--selected'
					: 'header__list-item'}
			>
				<a href="/cv">_c.v</a>
			</li>
			<li class="header__list-item-spacer"></li>
			<li
				class="header__list-item header__list-item--contact {page.url.pathname === '/contact'
					? 'header__list-item--selected'
					: ''}"
			>
				<a href="/contact">_contact-me</a>
			</li>
		</ul>
	</nav>
	<button onclick={toggleNav}>Toggle</button>
</header>

<style lang="scss">
	button {
		display: none;
	}
	.header {
		width: 100%;
		height: 56px;
		border-bottom: 1px solid var(--border-color);
		display: flex;
		position: relative;

		&__name-container {
			padding: 16px 24px;
			width: 80%;

			@media (min-width: 961px) {
				border-right: 1px solid var(--border-color);
				flex-basis: 18%;
			}

			@media (min-width: 1100px) {
				flex-basis: 25%;
			}
		}

		&__name {
			font-size: 16px;
			line-height: 24px;
			margin: 0;
			color: var(--primary-text-color);
			font-weight: 450;
		}

		&__nav {
			flex-grow: 1;
		}

		&__nav-list {
			list-style: none;
			padding: 0;
			margin: 0;
			display: flex;
			flex-direction: column;
			position: absolute;
			width: 100%;
			top: 56px;
			left: 0;
			background: var(--editor-background-color);
			overflow: hidden;
			height: 0;
			transition: height 100ms ease-in-out;
			border-bottom: 1px solid var(--border-color);
			transform: translateY(-1px);

			&--open {
				animation: navOpen 350ms forwards ease-in-out;
			}

			@media (min-width: 961px) {
				position: unset;
				flex-direction: row;
				background: transparent;
				height: 56px;
				border-bottom: 0;
				overflow: visible;
			}
		}

		&__list-item-spacer {
			@media (min-width: 1000px) {
				flex-grow: 1;
			}
		}

		&__list-item {
			border-bottom: 1px solid var(--border-color);
			position: relative;

			@media (min-width: 961px) {
				border-bottom: 0;
				border-right: 1px solid var(--border-color);
			}

			&--contact {
				@media (min-width: 961px) {
					border-right: 0;
				}

				@media (min-width: 1000px) {
					border-left: 1px solid var(--border-color);
				}
			}

			a {
				color: var(--primary-text-color);
				padding: 16px 32px;
				cursor: pointer;
				display: block;
				text-decoration: none;
				transition: 150ms color background ease-in-out;

				&:hover {
					background: #1e2d3d74;
					color: white;
				}
			}

			&--selected {
				a {
					color: white;
				}

				&::after {
					content: '';
					position: absolute;
					bottom: -1px;
					left: 0;
					width: 100%;
					height: 3px;
					background-color: var(--primary-highlight);
				}
			}
		}
	}

	@keyframes navOpen {
		0% {
			height: 0;
			transform: translateY(-1px);
		}

		1% {
			transform: translateY(0px);
		}

		99% {
			height: 270px;
			transform: translateY(0px);
		}
		100% {
			height: 270px;
			transform: translateY(0px);
		}
	}
</style>
