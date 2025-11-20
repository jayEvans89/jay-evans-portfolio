<footer>
	<nav>
		<ul>
			<li class="find-me">
				<p>Find me at:</p>
			</li>
			<li>
				<a href="https://www.linkedin.com/in/james-evans-778674129/" title="LinkedIn profile">
					<svg
						width="24"
						height="24"
						viewBox="0 0 24 24"
						fill="none"
						xmlns="http://www.w3.org/2000/svg"
					>
						<path
							d="M6.94048 4.99993C6.94011 5.81424 6.44608 6.54702 5.69134 6.85273C4.9366 7.15845 4.07187 6.97605 3.5049 6.39155C2.93793 5.80704 2.78195 4.93715 3.1105 4.19207C3.43906 3.44699 4.18654 2.9755 5.00048 2.99993C6.08155 3.03238 6.94097 3.91837 6.94048 4.99993ZM7.00048 8.47993H3.00048V20.9999H7.00048V8.47993ZM13.3205 8.47993H9.34048V20.9999H13.2805V14.4299C13.2805 10.7699 18.0505 10.4299 18.0505 14.4299V20.9999H22.0005V13.0699C22.0005 6.89993 14.9405 7.12993 13.2805 10.1599L13.3205 8.47993Z"
							fill="currentColor"
						/>
					</svg>
				</a>
			</li>
			<li class="spacer"></li>
			<li class="github-item">
				<a class="github-item__link" href="https://github.com/jayEvans89">
					<span class="github-item__username">@jayEvans89</span>
					<svg
						width="20"
						height="20"
						viewBox="0 0 20 20"
						fill="none"
						xmlns="http://www.w3.org/2000/svg"
					>
						<path
							d="M10 0C4.475 0 0 4.475 0 10C0 14.425 2.8625 18.1625 6.8375 19.4875C7.3375 19.575 7.525 19.275 7.525 19.0125C7.525 18.775 7.5125 17.9875 7.5125 17.15C5 17.6125 4.35 16.5375 4.15 15.975C4.0375 15.6875 3.55 14.8 3.125 14.5625C2.775 14.375 2.275 13.9125 3.1125 13.9C3.9 13.8875 4.4625 14.625 4.65 14.925C5.55 16.4375 6.9875 16.0125 7.5625 15.75C7.65 15.1 7.9125 14.6625 8.20002 14.4125C5.975 14.1625 3.65 13.3 3.65 9.475C3.65 8.3875 4.0375 7.4875 4.675 6.7875C4.575 6.5375 4.225 5.5125 4.775 4.1375C4.775 4.1375 5.6125 3.875 7.525 5.1625C8.32502 4.9375 9.17502 4.825 10.025 4.825C10.875 4.825 11.725 4.9375 12.525 5.1625C14.4375 3.8625 15.275 4.1375 15.275 4.1375C15.825 5.5125 15.475 6.5375 15.375 6.7875C16.0125 7.4875 16.4 8.375 16.4 9.475C16.4 13.3125 14.0625 14.1625 11.8375 14.4125C12.2 14.725 12.5125 15.325 12.5125 16.2625C12.5125 17.6 12.5 18.675 12.5 19.0125C12.5 19.275 12.6875 19.5875 13.1875 19.4875C17.258 18.1133 19.9989 14.2963 20 10C20 4.475 15.525 0 10 0Z"
							fill="currentColor"
						/>
					</svg>
				</a>
			</li>
		</ul>
	</nav>
</footer>

<style lang="scss">
	footer {
		height: 56px;
		border-top: 1px solid var(--border-color);
		display: flex;
	}

	nav {
		width: 100%;

		ul {
			height: 100%;
			list-style-type: none;
			padding: 0;
			margin: 0;
			display: flex;
			flex-direction: row;

			li {
				display: flex;
				align-items: center;
				justify-content: center;
				border-right: 1px solid var(--border-color);

				a {
					padding: 16px;
					display: block;
					height: 100%;
					width: 100%;
					transition: 150ms color ease-in-out;
					color: var(--primary-text-color);

					&:hover {
						color: white;
					}
				}
			}
		}
	}

	.find-me {
		flex: 1;
		align-items: center;
		justify-content: unset;
		padding: 16px;

		@media (min-width: 630px) {
			flex: 0 0 154px;
		}
	}

	.spacer {
		display: none;
		flex: 1;
		border: 0;

		@media (min-width: 630px) {
			display: block;
		}
	}

	.github-item {
		border-right: 0;

		@media (min-width: 630px) {
			border-left: 1px solid var(--border-color);
		}

		&__link {
			display: flex;
			align-items: center;
			gap: 8px;

			@media (min-width: 630px) {
				padding: 16px 32px;
			}
		}

		&__username {
			display: none;

			@media (min-width: 425px) {
				display: inline;
			}
		}
	}
</style>
