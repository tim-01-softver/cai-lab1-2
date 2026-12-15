<script>
// U 2. vežbi zameniti ovaj URL adresom dobijenom sa Render-a
const API_URL = 'https://cai-lab1-2-jfvo.onrender.com';

let tasks = $state([]);
let newTitle = $state('');
let author = $state('');
let loading = $state(true);
let errorMsg = $state('');

async function loadTasks() {
  try {
    const res = await fetch(API_URL);
    if (!res.ok) throw new Error('Greška pri učitavanju');
    tasks = await res.json();
  } catch (err) {
    errorMsg = 'Nije moguće povezati se sa PHP API-jem. Proverite da li server radi.';
  } finally {
    loading = false;
  }
}

async function addTask(e) {
  e.preventDefault();
  if (!newTitle.trim()) return;
  try {
    const res = await fetch(API_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ title: newTitle, author: author })
    });
    if (res.ok) {
      const created = await res.json();
      tasks = [...tasks, created];
      newTitle = '';
      author = '';
    }
  } catch (err) {
    errorMsg = 'Greška pri slanju zadatka!';
  }
}

$effect(() => {
  loadTasks();
});
</script>

<main>
  <h1>Timski Task Board (Svelte 5 + PHP)</h1>

  <form onsubmit={addTask}>
    <input
      type="text"
      bind:value={newTitle}
      placeholder="Unesite novi zadatak..."
    />
    <input
      type="text"
      bind:value={author}
      placeholder="Autor"
    />
    <button type="submit">Dodaj</button>
  </form>

  {#if errorMsg}
    <p class="error">{errorMsg}</p>
  {/if}

  {#if loading}
    <p>Učitavanje zadataka...</p>
  {:else}
    <p class="counter">Ukupno zadataka: {tasks.length}</p>
    <ul>
      {#each tasks as task (task.id)}
        <li>
          {task.done ? '✅' : '⏳'} {task.title}
          <p class="author">Autor: {task.author || 'Anonimno'}</p>
        </li>
      {/each}
    </ul>
  {/if}
</main>

<style>
  main {
    max-width: 500px;
    margin: 2rem auto;
    font-family: sans-serif;
    background: #f9f9f9;
    padding: 1.5rem;
    border-radius: 12px;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
  }

  h1 {
    text-align: center;
    font-size: 1.5rem;
    margin-bottom: 0.5rem;
  }

  .counter {
    text-align: center;
    font-weight: bold;
    margin: 0 0 1.5rem;
    color: #333;
  }

  form {
    display: flex;
    gap: 0.5rem;
    margin-bottom: 1.5rem;
    flex-wrap: wrap;
  }

  input {
    flex: 1;
    padding: 0.5rem;
    border: 1px solid #ccc;
    border-radius: 6px;
  }

  button {
    padding: 0.5rem 1rem;
    cursor: pointer;
    background: #2563eb;
    color: white;
    border: none;
    border-radius: 6px;
  }

  button:hover {
    background: #1e40af;
  }

  .error {
    color: red;
  }

  ul {
    list-style: none;
    padding: 0;
  }

  li {
    padding: 0.75rem;
    border-bottom: 1px solid #ddd;
    background: white;
    border-radius: 6px;
    margin-bottom: 0.5rem;
  }

  .author {
    margin: 0.25rem 0 0;
    color: #555;
    font-size: 0.9rem;
  }
</style>