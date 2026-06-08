<script>
	import { goto } from "$app/navigation";
</script>

<main>
	<div class="symbols" aria-hidden="true">
		<span>+</span><span>−</span><span>×</span><span>÷</span>
		<span>π</span><span>=</span><span>√</span><span>∑</span>
		<span>∞</span><span>%</span><span>²</span><span>±</span>
		<span>∫</span><span>∬</span><span>∭</span><span>∮</span>
		<span>Δ</span><span>θ</span><span>α</span><span>β</span>
		<span>γ</span><span>λ</span><span>μ</span><span>Ω</span>
		<span>φ</span><span>∂</span><span>∇</span><span>∏</span>
		<span>≠</span><span>≤</span><span>≥</span><span>∝</span>
		<span>³</span><span>⁴</span><span>∀</span><span>∃</span>
	</div>

	<div id="setup-screen">
		<h1>CALC-RUSH</h1>
		<div id="preset-options">
			<button on:click={() => goto('/settings')}>Settings</button>
			<button on:click={() => goto('/Play')}>Play</button>
			<button on:click={() => goto('/create')}>Create</button>
		</div>
	</div>
</main>

<style>
	main {
		display: flex;
		justify-content: center;
		align-items: center;
		height: 100vh;
		background: #1a1a2e;
		overflow: hidden;
		position: relative;
	}

	.symbols {
		position: absolute;
		width: 100%;
		height: 100%;
		top: 0;
		left: 0;
		pointer-events: none;
	}

	.symbols span {
		position: absolute;
		color: white;
		opacity: 0.06;
		user-select: none;
		font-family: "Times New Roman", serif;
	}

	.symbols span:nth-child(1)  { top: 5%;  left: 5%;  font-size: 8rem; }
	.symbols span:nth-child(2)  { top: 10%; left: 80%; font-size: 7rem; }
	.symbols span:nth-child(3)  { top: 25%; left: 55%; font-size: 9rem; }
	.symbols span:nth-child(4)  { top: 40%; left: 15%; font-size: 6rem; }
	.symbols span:nth-child(5)  { top: 60%; left: 70%; font-size: 10rem; }
	.symbols span:nth-child(6)  { top: 70%; left: 30%; font-size: 7rem; }
	.symbols span:nth-child(7)  { top: 80%; left: 85%; font-size: 8rem; }
	.symbols span:nth-child(8)  { top: 15%; left: 35%; font-size: 6rem; }
	.symbols span:nth-child(9)  { top: 85%; left: 10%; font-size: 9rem; }
	.symbols span:nth-child(10) { top: 50%; left: 90%; font-size: 7rem; }
	.symbols span:nth-child(11) { top: 35%; left: 45%; font-size: 5rem; }
	.symbols span:nth-child(12) { top: 75%; left: 55%; font-size: 8rem; }
	.symbols span:nth-child(13) { top: 2%;  left: 60%; font-size: 7rem; }
	.symbols span:nth-child(14) { top: 20%; left: 90%; font-size: 6rem; }
	.symbols span:nth-child(15) { top: 45%; left: 2%;  font-size: 9rem; }
	.symbols span:nth-child(16) { top: 55%; left: 40%; font-size: 5rem; }
	.symbols span:nth-child(17) { top: 90%; left: 65%; font-size: 7rem; }
	.symbols span:nth-child(18) { top: 65%; left: 20%; font-size: 8rem; }
	.symbols span:nth-child(19) { top: 30%; left: 75%; font-size: 6rem; }
	.symbols span:nth-child(20) { top: 92%; left: 40%; font-size: 9rem; }
	.symbols span:nth-child(21) { top: 8%;  left: 25%; font-size: 7rem; }
	.symbols span:nth-child(22) { top: 48%; left: 62%; font-size: 6rem; }
	.symbols span:nth-child(23) { top: 72%; left: 48%; font-size: 8rem; }
	.symbols span:nth-child(24) { top: 18%; left: 12%; font-size: 7rem; }
	.symbols span:nth-child(25) { top: 3%;  left: 42%; font-size: 9rem; }
	.symbols span:nth-child(26) { top: 33%; left: 88%; font-size: 6rem; }
	.symbols span:nth-child(27) { top: 58%; left: 8%;  font-size: 8rem; }
	.symbols span:nth-child(28) { top: 78%; left: 72%; font-size: 7rem; }
	.symbols span:nth-child(29) { top: 12%; left: 50%; font-size: 6rem; }
	.symbols span:nth-child(30) { top: 42%; left: 32%; font-size: 9rem; }
	.symbols span:nth-child(31) { top: 68%; left: 58%; font-size: 7rem; }
	.symbols span:nth-child(32) { top: 88%; left: 28%; font-size: 8rem; }
	.symbols span:nth-child(33) { top: 22%; left: 68%; font-size: 6rem; }
	.symbols span:nth-child(34) { top: 52%; left: 78%; font-size: 9rem; }
	.symbols span:nth-child(35) { top: 7%;  left: 18%; font-size: 7rem; }
	.symbols span:nth-child(36) { top: 38%; left: 95%; font-size: 6rem; }

	#setup-screen {
		text-align: center;
		position: relative;
		z-index: 1;
	}

	h1 {
		font-size: 3rem;
		color: white;
		margin-bottom: 2rem;
	}

	#preset-options {
		display: flex;
		gap: 1rem;
		justify-content: center;
	}

	button {
		padding: 1.2rem 1.8rem;
		font-size: 1.5rem;
		border-radius: 12px;
		border: none;
		background: #16213e;
		color: white;
		cursor: pointer;
		transition: background 0.2s, transform 0.1s;
	}

	button:hover {
		background: #0f3460;
		transform: scale(1.05);
	}
</style>