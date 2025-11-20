<div class="page">
	<div class="text-container">
		<h1>Hi all. I'm</h1>
		<p class="name">James Evans</p>
		<p class="job-title">> Front-end developer</p>

		<div class="github-section">
			<p class="comment">// find my profile on Github:</p>
			<p>
				<span class="const">const</span> <span class="variable">githubLink</span>
				<span class="operator">=</span>
				<a class="value" href="https://github.com/jayEvans89">https://github.com/jayEvans89</a>
			</p>
		</div>
	</div>

	<div class="blob blob1"></div>
	<div class="blob blob2"></div>
</div>

<style lang="scss">
	.page {
		height: 100%;
		width: 100%;
		display: grid;
		grid-template-columns: 24px 1fr 24px;
		position: relative;

		@media (min-width: 961px) {
			grid-template-columns: 18% auto;
		}
	}

	.text-container {
		grid-column: 2 / 3;
		display: flex;
		flex-direction: column;
		justify-content: center;
		height: 100%;
	}

	h1 {
		font-weight: 450;
		font-size: 18px;
		line-height: 27px;
		color: var(--primary-text-color);
		margin: 0;
	}

	.name {
		font-size: 48px;
		line-height: 57px;
		color: white;
		margin: 0;

		@media (min-width: 769px) {
			font-size: 60px;
			line-height: 66px;
		}
	}

	.job-title {
		font-size: 20px;
		line-height: 30px;
		color: #615fff;
		margin: 8px 0 0;

		@media (min-width: 769px) {
			font-size: 30px;
			line-height: 42px;
		}
	}

	.github-section {
		margin-top: 45px;

		p {
			margin: 0;
		}
	}

	.blob {
		position: absolute;
		width: 200px;
		height: 200px;
		filter: blur(70px);
		mix-blend-mode: screen;
		opacity: 0.95;

		@media (min-width: 768px) {
			width: 300px;
			height: 300px;
			filter: blur(100px);
		}

		@media (min-width: 1024px) {
			width: 300px;
			height: 300px;
		}
	}

	.blob::before {
		content: '';
		position: absolute;
		inset: 0;
		border-radius: 50%;
		background: inherit;
		filter: blur(120px);

		@media (min-width: 768px) {
			filter: blur(120px);
		}
	}

	.blob1 {
		background: radial-gradient(circle, #19f3cc 0%, #00bfae 40%, transparent 70%);
		top: 25%;
		left: 22%;
		animation: blobMoveSmall 10s infinite ease-in-out;

		@media (min-width: 768px) {
			top: 8%;
			left: 42%;
			animation: blobMoveSmall 10s infinite ease-in-out;
		}

		@media (min-width: 1024px) {
			top: 8%;
			left: 42%;
			animation: blobMoveSmall 10s infinite ease-in-out;
		}
	}

	.blob2 {
		background: radial-gradient(circle, #6a5bff 0%, #3e3dff 40%, transparent 70%);
		top: 45%;
		left: 40%;
		animation: blobMoveAnti 10s infinite ease-in-out;

		@media (min-width: 768px) {
			top: 40%;
			left: 55%;
			animation: blobMoveAnti 10s infinite ease-in-out;
		}

		@media (min-width: 1024px) {
			top: 40%;
			left: 55%;
			animation: blobMoveAnti 10s infinite ease-in-out;
		}
	}

	@keyframes blobMoveSmall {
		0% {
			transform: rotate(0deg) translateY(10px) rotate(0deg);
		}

		100% {
			transform: rotate(360deg) translateY(10px) rotate(-360deg);
		}
	}

	@keyframes blobMoveAntiSmall {
		0% {
			transform: rotate(0deg) translateY(-10px) rotate(0deg);
		}

		100% {
			transform: rotate(360deg) translateY(-10px) rotate(-360deg);
		}
	}

	@keyframes blobMove {
		0% {
			transform: rotate(0deg) translateY(40px) rotate(0deg);
		}

		100% {
			transform: rotate(360deg) translateY(40px) rotate(-360deg);
		}
	}

	@keyframes blobMoveAnti {
		0% {
			transform: rotate(0deg) translateY(-40px) rotate(0deg);
		}

		100% {
			transform: rotate(360deg) translateY(-40px) rotate(-360deg);
		}
	}
</style>
