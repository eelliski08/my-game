<script>
  import { goto } from "$app/navigation";
  import { onMount } from "svelte";

  let sets = [];
  let currentSet = null;
  let setName = "";
  let question = "";
  let correctAnswer = "";
  let wrong1 = "";
  let wrong2 = "";
  let wrong3 = "";
  let view = "list"; // list | edit | play
  let selected = null;
  let questionNum = 0;
  let score = 0;
  let gameOver = false;
  let shuffledQuestions = [];

  function saveToStorage() {
    localStorage.setItem("customSets", JSON.stringify(sets));
  }

  function createNewSet() {
    currentSet = { id: Date.now(), name: "Untitled set", questions: [] };
    setName = currentSet.name;
    view = "edit";
  }

  function openSet(set) {
    currentSet = set;
    setName = set.name;
    view = "edit";
  }

  function deleteSet(id) {
    sets = sets.filter(s => s.id !== id);
    saveToStorage();
  }

  function saveSetName() {
    currentSet.name = setName || "Untitled set";
    if (!sets.find(s => s.id === currentSet.id)) {
      sets = [...sets, currentSet];
    } else {
      sets = sets.map(s => s.id === currentSet.id ? currentSet : s);
    }
    saveToStorage();
  }

  function addQuestion() {
    if (!question || !correctAnswer || !wrong1 || !wrong2 || !wrong3) return;
    currentSet.questions = [...currentSet.questions, {
      q: question,
      a: correctAnswer,
      wrong: [wrong1, wrong2, wrong3]
    }];
    saveSetName();
    question = "";
    correctAnswer = "";
    wrong1 = "";
    wrong2 = "";
    wrong3 = "";
  }

  function deleteQuestion(i) {
    currentSet.questions = currentSet.questions.filter((_, idx) => idx !== i);
    saveSetName();
  }

  function startPlay() {
    if (currentSet.questions.length === 0) return;
    shuffledQuestions = [...currentSet.questions].sort(() => Math.random() - 0.5);
    questionNum = 0;
    score = 0;
    selected = null;
    gameOver = false;
    view = "play";
  }

  function choose(option) {
    if (selected !== null) return;
    selected = option;
    if (option === shuffledQuestions[questionNum].a) score += 1;
    setTimeout(() => {
      if (option !== shuffledQuestions[questionNum].a) {
        gameOver = true;
        return;
      }
      if (questionNum + 1 >= shuffledQuestions.length) {
        gameOver = true;
        return;
      }
      questionNum += 1;
      selected = null;
    }, 1200);
  }

  function restartPlay() {
    shuffledQuestions = [...currentSet.questions].sort(() => Math.random() - 0.5);
    questionNum = 0;
    score = 0;
    selected = null;
    gameOver = false;
  }

  onMount(() => {
    const saved = localStorage.getItem("customSets");
    if (saved) sets = JSON.parse(saved);
  });

  const colors = ["#e94560", "#0f3460", "#1d9e75", "#e6a817"];

  $: currentOptions = shuffledQuestions[questionNum]
    ? [shuffledQuestions[questionNum].a, ...shuffledQuestions[questionNum].wrong].sort(() => Math.random() - 0.5)
    : [];

  let optionsCache = [];
  $: if (questionNum >= 0 && shuffledQuestions[questionNum] && selected === null) {
    optionsCache = [shuffledQuestions[questionNum].a, ...shuffledQuestions[questionNum].wrong].sort(() => Math.random() - 0.5);
  }
</script>

<main>
  <!-- HOME LIST VIEW -->
  {#if view === "list"}
    <div class="hud">
      <h1>My Question Sets</h1>
      <button class="back-btn" on:click={() => goto('/')}>← Home</button>
    </div>

    <div class="list-body">
      {#if sets.length === 0}
        <p class="empty">No sets yet. Create one!</p>
      {/if}
      {#each sets as set}
        <div class="set-card">
          <div class="set-info" on:click={() => openSet(set)}>
            <span class="set-name">{set.name}</span>
            <span class="set-count">{set.questions.length} questions</span>
          </div>
          <button class="delete-btn" on:click={() => deleteSet(set.id)}>✕</button>
        </div>
      {/each}
      <button class="create-btn" on:click={createNewSet}>+ New Set</button>
    </div>

  <!-- EDIT VIEW -->
  {:else if view === "edit"}
    <div class="hud">
      <input class="set-name-input" bind:value={setName} on:blur={saveSetName} placeholder="Set name..." />
      <div style="display:flex; gap: 0.8rem;">
        {#if currentSet.questions.length > 0}
          <button class="play-btn" on:click={startPlay}>▶ Play</button>
        {/if}
        <button class="back-btn" on:click={() => { saveSetName(); view = 'list'; }}>← Back</button>
      </div>
    </div>

    <div class="edit-body">
      <div class="add-question-form">
        <input bind:value={question} placeholder="Question" />
        <input bind:value={correctAnswer} placeholder="Correct answer" class="correct-input" />
        <div class="wrong-row">
          <input bind:value={wrong1} placeholder="Wrong answer 1" />
          <input bind:value={wrong2} placeholder="Wrong answer 2" />
          <input bind:value={wrong3} placeholder="Wrong answer 3" />
        </div>
        <button class="add-btn" on:click={addQuestion}
          disabled={!question || !correctAnswer || !wrong1 || !wrong2 || !wrong3}>
          + Add Question
        </button>
      </div>

      {#if currentSet.questions.length > 0}
        <div class="question-list">
          {#each currentSet.questions as q, i}
            <div class="q-card">
              <div class="q-info">
                <span class="q-num">{i + 1}</span>
                <div>
                  <p class="q-text">{q.q}</p>
                  <p class="q-answer">Correct: {q.a}</p>
                </div>
              </div>
              <button class="delete-btn" on:click={() => deleteQuestion(i)}>✕</button>
            </div>
          {/each}
        </div>
      {/if}
    </div>

  <!-- PLAY VIEW -->
  {:else if view === "play"}
    {#if gameOver}
      <div class="gameover">
        <h1>{selected === shuffledQuestions[questionNum]?.a ? 'Complete!' : 'Game Over!'}</h1>
        <p class="final-score">Score: {score} / {shuffledQuestions.length}</p>
        <div class="gameover-btns">
          <button class="play-again" on:click={restartPlay}>Play Again</button>
          <button class="home-btn" on:click={() => { view = 'edit'; }}>← Back to Set</button>
        </div>
      </div>
    {:else}
      <div class="hud">
        <span class="score">Score: {score}</span>
        <span class="progress">{questionNum + 1} / {shuffledQuestions.length}</span>
        <button class="quit" on:click={() => { view = 'edit'; }}>✕</button>
      </div>

      <div class="question-box">
        <p class="question">{shuffledQuestions[questionNum].q}</p>
      </div>

      <div class="answers">
        {#each optionsCache as option, i}
          <button
            class="answer-btn"
            style="background: {selected ? (option === shuffledQuestions[questionNum].a ? '#1d9e75' : option === selected ? '#e94560' : '#16213e') : colors[i]}"
            on:click={() => choose(option)}
            disabled={selected !== null}
          >
            {option}
          </button>
        {/each}
      </div>
    {/if}
  {/if}
</main>

<style>
  main {
    display: flex;
    flex-direction: column;
    min-height: 100vh;
    background: #1a1a2e;
    color: white;
    font-family: "Times New Roman", serif;
  }

  .hud {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1.2rem 1.5rem;
    border-bottom: 1px solid #16213e;
  }

  h1 { font-size: 1.8rem; margin: 0; }

  .back-btn {
    padding: 0.6rem 1.2rem;
    font-size: 1rem;
    border-radius: 10px;
    border: none;
    background: #e94560;
    color: white;
    cursor: pointer;
    transition: opacity 0.2s;
  }
  .back-btn:hover { opacity: 0.85; }

  .play-btn {
    padding: 0.6rem 1.2rem;
    font-size: 1rem;
    border-radius: 10px;
    border: none;
    background: #1d9e75;
    color: white;
    cursor: pointer;
    transition: opacity 0.2s;
  }
  .play-btn:hover { opacity: 0.85; }

  .list-body {
    padding: 1.5rem;
    display: flex;
    flex-direction: column;
    gap: 0.8rem;
  }

  .empty { color: #aaa; text-align: center; margin-top: 2rem; }

  .set-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: #16213e;
    border-radius: 12px;
    padding: 1rem 1.2rem;
    cursor: pointer;
  }

  .set-info { display: flex; flex-direction: column; gap: 0.2rem; }
  .set-name { font-size: 1.1rem; font-weight: bold; }
  .set-count { font-size: 0.85rem; color: #aaa; }

  .delete-btn {
    background: none;
    border: none;
    color: #e94560;
    font-size: 1.1rem;
    cursor: pointer;
  }

  .create-btn {
    margin-top: 0.5rem;
    padding: 0.9rem;
    font-size: 1.1rem;
    border-radius: 12px;
    border: 2px dashed #0f3460;
    background: none;
    color: #aaa;
    cursor: pointer;
    transition: color 0.2s, border-color 0.2s;
  }
  .create-btn:hover { color: white; border-color: white; }

  .set-name-input {
    font-size: 1.5rem;
    font-family: "Times New Roman", serif;
    background: none;
    border: none;
    border-bottom: 1px solid #0f3460;
    color: white;
    outline: none;
    width: 50%;
    padding: 0.2rem 0;
  }

  .edit-body { padding: 1.5rem; }

  .add-question-form {
    display: flex;
    flex-direction: column;
    gap: 0.8rem;
    background: #16213e;
    padding: 1.2rem;
    border-radius: 12px;
    margin-bottom: 1.5rem;
  }

  .add-question-form input {
    padding: 0.7rem 1rem;
    border-radius: 8px;
    border: 1px solid #0f3460;
    background: #1a1a2e;
    color: white;
    font-size: 1rem;
    font-family: "Times New Roman", serif;
    outline: none;
  }

  .correct-input { border-color: #1d9e75 !important; }

  .wrong-row {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 0.8rem;
  }

  .add-btn {
    padding: 0.8rem;
    font-size: 1rem;
    border-radius: 10px;
    border: none;
    background: #1d9e75;
    color: white;
    cursor: pointer;
    transition: opacity 0.2s;
  }
  .add-btn:disabled { opacity: 0.4; cursor: default; }
  .add-btn:not(:disabled):hover { opacity: 0.85; }

  .question-list { display: flex; flex-direction: column; gap: 0.8rem; }

  .q-card {
    display: flex;
    align-items: center;
    justify-content: space-between;
    background: #16213e;
    border-radius: 10px;
    padding: 0.9rem 1.1rem;
  }

  .q-info { display: flex; align-items: center; gap: 1rem; }
  .q-num { font-size: 1.2rem; color: #aaa; min-width: 24px; }
  .q-text { margin: 0; font-size: 1rem; }
  .q-answer { margin: 0; font-size: 0.85rem; color: #1d9e75; }

  /* Play styles */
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

  .score { font-weight: bold; font-size: 1.3rem; }
  .progress { color: #aaa; font-size: 1rem; }
  .quit { background: none; border: none; color: #e94560; font-size: 1.3rem; cursor: pointer; }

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

  .gameover-btns { display: flex; gap: 1rem; margin-top: 1rem; }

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