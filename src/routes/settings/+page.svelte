<script>
  import { goto } from "$app/navigation";

  let questionCount = null;

  function selectCount(n) {
    questionCount = n;
    localStorage.setItem('questionCount', JSON.stringify(n));
  }
</script>

<main>
  <button class="back-btn" on:click={() => goto('/')}>← Home</button>

  <div id="setup-screen">
    <h1>How many questions?</h1>

    <div id="preset-options">
      <button class:selected={questionCount === 5} on:click={() => selectCount(5)}>5</button>
      <button class:selected={questionCount === 10} on:click={() => selectCount(10)}>10</button>
      <button class:selected={questionCount === 15} on:click={() => selectCount(15)}>15</button>
      <button class:selected={questionCount === 20} on:click={() => selectCount(20)}>20</button>
      <button class:selected={questionCount === 'endless'} on:click={() => selectCount('endless')}>∞ Endless</button>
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
    position: relative;
  }

  .back-btn {
    position: absolute;
    top: 1.5rem;
    left: 1.5rem;
    padding: 0.6rem 1.2rem;
    font-size: 1rem;
    border-radius: 10px;
    border: none;
    background: #e94560;
    color: white;
    cursor: pointer;
    transition: background 0.2s, transform 0.1s;
  }

  .back-btn:hover {
    background: #c73652;
    transform: scale(1.05);
  }

  #setup-screen {
    text-align: center;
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

  .selected {
    background: #0f3460;
    outline: 2px solid white;
  }
</style>