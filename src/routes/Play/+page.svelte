<script>
  import { goto } from "$app/navigation";
  import { onMount } from "svelte";

  let questionCount = null;
  let isEndless = false;
  let currentQuestion = null;
  let score = 0;
  let questionNum = 1;
  let selected = null;
  let gameOver = false;

  const topics = ["algebra", "trigonometry", "calculus_derivatives", "calculus_integrals", "limits"];

  const questions = {
    algebra: [
      { q: "Solve: 2x + 6 = 14", a: "x = 4", wrong: ["x = 3", "x = 5", "x = 7"] },
      { q: "Factor: x² - 9", a: "(x+3)(x-3)", wrong: ["(x+3)²", "(x-3)²", "(x+9)(x-1)"] },
      { q: "Solve: x² - 5x + 6 = 0", a: "x = 2 or x = 3", wrong: ["x = 1 or x = 6", "x = -2 or x = -3", "x = 2 or x = -3"] },
      { q: "Simplify: (x² · x³)", a: "x⁵", wrong: ["x⁶", "x⁴", "2x⁵"] },
      { q: "Solve: |x - 3| = 5", a: "x = 8 or x = -2", wrong: ["x = 8", "x = 2 or x = -8", "x = -2"] },
      { q: "Expand: (x + 2)²", a: "x² + 4x + 4", wrong: ["x² + 2x + 4", "x² + 4", "x² + 4x"] },
    ],
    trigonometry: [
      { q: "sin(30°) = ?", a: "1/2", wrong: ["√3/2", "√2/2", "1"] },
      { q: "cos(60°) = ?", a: "1/2", wrong: ["√3/2", "0", "√2/2"] },
      { q: "tan(45°) = ?", a: "1", wrong: ["0", "√3", "1/√3"] },
      { q: "sin²(x) + cos²(x) = ?", a: "1", wrong: ["0", "2", "sin(2x)"] },
      { q: "cos(0°) = ?", a: "1", wrong: ["0", "-1", "√2/2"] },
      { q: "sin(90°) = ?", a: "1", wrong: ["0", "√3/2", "1/2"] },
      { q: "What is the period of sin(x)?", a: "2π", wrong: ["π", "π/2", "4π"] },
    ],
    calculus_derivatives: [
      { q: "d/dx [x³] = ?", a: "3x²", wrong: ["x²", "3x³", "2x³"] },
      { q: "d/dx [sin(x)] = ?", a: "cos(x)", wrong: ["-cos(x)", "-sin(x)", "tan(x)"] },
      { q: "d/dx [eˣ] = ?", a: "eˣ", wrong: ["xeˣ", "eˣ⁻¹", "1/eˣ"] },
      { q: "d/dx [ln(x)] = ?", a: "1/x", wrong: ["x", "ln(x)/x", "1/ln(x)"] },
      { q: "d/dx [x⁵] = ?", a: "5x⁴", wrong: ["4x⁵", "5x⁵", "x⁴"] },
      { q: "d/dx [cos(x)] = ?", a: "-sin(x)", wrong: ["sin(x)", "-cos(x)", "tan(x)"] },
      { q: "d/dx [x² + 3x] = ?", a: "2x + 3", wrong: ["2x", "x + 3", "2x² + 3"] },
    ],
    calculus_integrals: [
      { q: "∫ x² dx = ?", a: "x³/3 + C", wrong: ["x³ + C", "2x + C", "x²/2 + C"] },
      { q: "∫ cos(x) dx = ?", a: "sin(x) + C", wrong: ["-sin(x) + C", "cos(x) + C", "tan(x) + C"] },
      { q: "∫ eˣ dx = ?", a: "eˣ + C", wrong: ["xeˣ + C", "eˣ/x + C", "eˣ⁺¹ + C"] },
      { q: "∫ 1/x dx = ?", a: "ln|x| + C", wrong: ["1/x² + C", "x ln(x) + C", "-1/x + C"] },
      { q: "∫ sin(x) dx = ?", a: "-cos(x) + C", wrong: ["cos(x) + C", "-sin(x) + C", "sin(x) + C"] },
      { q: "∫ 3x² dx = ?", a: "x³ + C", wrong: ["3x³ + C", "x² + C", "6x + C"] },
    ],
    limits: [
      { q: "lim(x→0) sin(x)/x = ?", a: "1", wrong: ["0", "∞", "undefined"] },
      { q: "lim(x→∞) 1/x = ?", a: "0", wrong: ["1", "∞", "-1"] },
      { q: "lim(x→2) x² = ?", a: "4", wrong: ["2", "8", "undefined"] },
      { q: "lim(x→0) (1 + x)^(1/x) = ?", a: "e", wrong: ["1", "0", "∞"] },
      { q: "lim(x→∞) (x+1)/x = ?", a: "1", wrong: ["0", "∞", "x"] },
      { q: "lim(x→3) (x²-9)/(x-3) = ?", a: "6", wrong: ["3", "0", "undefined"] },
    ],
  };

  let usedQuestions = [];

  function getRandomQuestion() {
    const topic = topics[Math.floor(Math.random() * topics.length)];
    const pool = questions[topic];
    const available = pool.filter((_, i) => !usedQuestions.includes(topic + i));
    if (available.length === 0) { usedQuestions = []; return getRandomQuestion(); }
    const idx = Math.floor(Math.random() * available.length);
    const q = available[idx];
    usedQuestions.push(topic + pool.indexOf(q));
    const shuffled = [q.a, ...q.wrong].sort(() => Math.random() - 0.5);
    return { question: q.q, correct: q.a, options: shuffled };
  }

  function choose(option) {
    if (selected !== null) return;
    selected = option;
    if (option === currentQuestion.correct) {
      score += 1;
      if (!isEndless && questionNum >= questionCount) {
        setTimeout(() => { gameOver = true; }, 1200);
        return;
      }
      setTimeout(() => {
        questionNum += 1;
        selected = null;
        currentQuestion = getRandomQuestion();
      }, 1200);
    } else {
      setTimeout(() => { gameOver = true; }, 1200);
    }
  }

  function restart() {
    score = 0;
    questionNum = 1;
    gameOver = false;
    selected = null;
    usedQuestions = [];
    currentQuestion = getRandomQuestion();
  }

  onMount(() => {
    const saved = localStorage.getItem('questionCount');
    if (saved) {
      const val = JSON.parse(saved);
      if (val === 'endless') { isEndless = true; }
      else { questionCount = val; }
    } else {
      questionCount = 10;
    }
    currentQuestion = getRandomQuestion();
  });

  const colors = ["#e94560", "#0f3460", "#1d9e75", "#e6a817"];
</script>

<main>
  {#if gameOver}
    <div class="gameover">
      <h1>{selected === currentQuestion?.correct ? 'Complete!' : 'Game Over!'}</h1>
      <p class="final-score">Score: {score}</p>
      {#if isEndless}
        <p class="sub">You reached question {questionNum}</p>
      {:else}
        <p class="sub">You answered {score} / {questionCount} correctly</p>
      {/if}
      <div class="gameover-btns">
        <button class="play-again" on:click={restart}>Play Again</button>
        <button class="home-btn" on:click={() => goto('/')}>← Home</button>
      </div>
    </div>

  {:else if currentQuestion}
    <div class="hud">
      <span class="score">Score: {score}</span>
      {#if isEndless}
        <span class="progress">{questionNum} — Endless</span>
      {:else}
        <span class="progress">{questionNum} / {questionCount}</span>
      {/if}
      <button class="quit" on:click={() => goto('/')}>✕</button>
    </div>

    <div class="question-box">
      <p class="question">{currentQuestion.question}</p>
    </div>

    <div class="answers">
      {#each currentQuestion.options as option, i}
        <button
          class="answer-btn"
          style="background: {selected ? (option === currentQuestion.correct ? '#1d9e75' : option === selected ? '#e94560' : '#16213e') : colors[i]}"
          on:click={() => choose(option)}
          disabled={selected !== null}
        >
          {option}
        </button>
      {/each}
    </div>
  {/if}
</main>

<style>
  main {
    display: flex;
    flex-direction: column;
    height: 100vh;
    background: #1a1a2e;
    color: white;
    font-family: "Times New Roman", serif;
  }

  .hud {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 1.5rem;
    font-size: 1.2rem;
    font-family: sans-serif;
  }

  .score { font-weight: bold; font-size: 1.3rem; }
  .progress { color: #aaa; font-size: 1rem; }

  .quit {
    background: none;
    border: none;
    color: #e94560;
    font-size: 1.3rem;
    cursor: pointer;
  }

  .question-box {
    display: flex;
    justify-content: center;
    align-items: center;
    flex: 1;
    padding: 2rem;
  }

  .question {
    font-size: 2.2rem;
    text-align: center;
    background: #16213e;
    padding: 2rem 3rem;
    border-radius: 16px;
    max-width: 700px;
  }

  .answers {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1rem;
    padding: 1rem 1.5rem 2rem;
  }

  .answer-btn {
    padding: 1.5rem;
    font-size: 1.3rem;
    font-family: "Times New Roman", serif;
    border: none;
    border-radius: 12px;
    color: white;
    cursor: pointer;
    transition: opacity 0.2s, transform 0.1s;
  }

  .answer-btn:hover:not(:disabled) { opacity: 0.85; transform: scale(1.02); }
  .answer-btn:disabled { cursor: default; }

  .gameover {
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    height: 100vh;
    gap: 1rem;
  }

  .gameover h1 { font-size: 3rem; }
  .final-score { font-size: 2rem; font-weight: bold; }
  .sub { color: #aaa; font-size: 1rem; }

  .gameover-btns {
    display: flex;
    gap: 1rem;
    margin-top: 1rem;
  }

  .play-again, .home-btn {
    padding: 0.8rem 2rem;
    font-size: 1.1rem;
    border: none;
    border-radius: 12px;
    cursor: pointer;
    transition: opacity 0.2s;
  }

  .play-again { background: #1d9e75; color: white; }
  .home-btn { background: #e94560; color: white; }
  .play-again:hover, .home-btn:hover { opacity: 0.85; }
</style>