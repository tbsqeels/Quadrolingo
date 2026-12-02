// @ts-nocheck
const TARGET_REPS = 6;
const DAILY_GOAL = 10;
const STORAGE_KEY = 'fluentoData';
const DAILY_KEY = 'fluentoDaily';

let words = [];
let currentQueue = [];
let currentCardIndex = 0;
let isFlipped = false;

function getDailyProgress() {
  const today = new Date().toDateString();
  const saved = JSON.parse(localStorage.getItem(DAILY_KEY));
  if (saved && saved.date === today) {
    return saved.count;
  }
  return 0;
}

function incrementDailyProgress() {
  const today = new Date().toDateString();
  const count = getDailyProgress() + 1;
  localStorage.setItem(DAILY_KEY, JSON.stringify({ date: today, count }));
}

async function initApp() {
  const saved = JSON.parse(localStorage.getItem(STORAGE_KEY));

  if (saved && saved.length > 0) {
    words = saved;
    updateHomeStats();
    return;
  }

  try {
    const response = await fetch('words.json');
    if (!response.ok) throw new Error('Не удалось загрузить words.json');
    const externalWords = await response.json();

    words = externalWords.map(item => ({
      ...item,
      reps: 0
    }));

    saveData();
  } catch (error) {
    console.error(error);
    alert('Ошибка загрузки words.json. Запустите сайт через локальный сервер.');
  }
}

function saveData() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(words));
  updateHomeStats();
}

function showScreen(name) {
  document.querySelectorAll('.screen').forEach(s => s.classList.remove('active'));
  document.getElementById(`screen-${name}`).classList.add('active');
  document.getElementById('backHomeBtn').hidden = (name === 'home');

  if (name === 'home') updateHomeStats();
  if (name === 'dict') renderDict();
}

function updateHomeStats() {
  const newCount = words.filter(w => w.reps === 0).length;
  const learnedCount = words.filter(w => w.reps >= TARGET_REPS).length;
  const learningCount = words.length - newCount - learnedCount;

  const dailyCount = getDailyProgress();
  const dailyPercent = Math.min(100, Math.round((dailyCount / DAILY_GOAL) * 100));

  document.getElementById('dailyText').textContent = `${dailyCount} / ${DAILY_GOAL} упражнений`;
  document.getElementById('progressFill').style.width = `${dailyPercent}%`;
  document.getElementById('statNew').textContent = newCount;
  document.getElementById('statLearning').textContent = learningCount;
  document.getElementById('statLearned').textContent = learnedCount;
}

function startCards(mode) {
  if (mode === 'new') {
    currentQueue = words.filter(w => w.reps === 0);
    document.getElementById('cardsTitle').textContent = '✨ Новые слова';
  } else {
    currentQueue = words.filter(w => w.reps > 0);
    document.getElementById('cardsTitle').textContent = '🔁 Повторение слов';
  }

  currentCardIndex = 0;
  isFlipped = false;
  showScreen('cards');
  renderCard();
}

function renderCard() {
  const wordEl = document.getElementById('cardWord');
  const hintEl = document.getElementById('cardHint');
  const statusEl = document.getElementById('cardStatus');
  const actionsEl = document.getElementById('cardActions');

  if (!currentQueue.length) {
    wordEl.textContent = 'Слов в этой категории нет';
    hintEl.textContent = 'Вернитесь на главную или добавьте новые слова в словарь';
    statusEl.textContent = 'Пусто';
    actionsEl.style.visibility = 'hidden';
    return;
  }

  actionsEl.style.visibility = 'visible';
  const item = currentQueue[currentCardIndex];
  wordEl.textContent = isFlipped ? item.ru : item.en;
  hintEl.textContent = isFlipped ? 'Перевод' : 'Нажмите на карточку, чтобы увидеть перевод';

  if (item.reps === 0) {
    statusEl.textContent = 'Новое слово';
  } else if (item.reps >= TARGET_REPS) {
    statusEl.textContent = 'Изучено';
  } else {
    statusEl.textContent = 'На повторении';
  }
}

function flipCard() {
  if (!currentQueue.length) return;
  isFlipped = !isFlipped;
  renderCard();
}

function nextCard(remembered) {
  if (!currentQueue.length) return;

  const currentWord = currentQueue[currentCardIndex];
  if (remembered) {
    currentWord.reps += 1;
    incrementDailyProgress();
    saveData();
  }

  currentCardIndex++;
  isFlipped = false;

  if (currentCardIndex >= currentQueue.length) {
    alert('Сессия завершена!');
    showScreen('home');
  } else {
    renderCard();
  }
}

function startQuiz() {
  showScreen('quiz');
  nextQuestion();
}

function nextQuestion() {
  const optionsEl = document.getElementById('quizOptions');
  const feedbackEl = document.getElementById('quizFeedback');
  optionsEl.innerHTML = '';
  feedbackEl.textContent = '';

  if (words.length < 4) {
    document.getElementById('quizWord').textContent = 'Добавьте минимум 4 слова в словарь';
    return;
  }

  const unlearned = words.filter(w => w.reps < TARGET_REPS);
  const pool = unlearned.length ? unlearned : words;
  const target = pool[Math.floor(Math.random() * pool.length)];

  document.getElementById('quizWord').textContent = target.en;

  const choices = new Set([target.ru]);
  while (choices.size < 4) {
    const randomRu = words[Math.floor(Math.random() * words.length)].ru;
    choices.add(randomRu);
  }

  Array.from(choices)
    .sort(() => Math.random() - 0.5)
    .forEach(answer => {
      const btn = document.createElement('button');
      btn.className = 'option-btn';
      btn.textContent = answer;
      btn.addEventListener('click', () => handleQuizAnswer(btn, answer === target.ru, target));
      optionsEl.appendChild(btn);
    });
}

function handleQuizAnswer(btn, isCorrect, wordObj) {
  document.querySelectorAll('.option-btn').forEach(b => { b.disabled = true; });
  const feedbackEl = document.getElementById('quizFeedback');

  if (isCorrect) {
    btn.classList.add('correct');
    wordObj.reps += 1;
    incrementDailyProgress();
    saveData();
    feedbackEl.style.color = 'var(--success)';
    feedbackEl.textContent = 'Верно!';
  } else {
    btn.classList.add('wrong');
    feedbackEl.style.color = 'var(--error)';
    feedbackEl.textContent = `Неверно. Правильный перевод: ${wordObj.ru}`;
  }

  setTimeout(nextQuestion, 1100);
}

function renderDict() {
  const list = document.getElementById('wordList');
  list.innerHTML = '';

  words.forEach(w => {
    const isDone = w.reps >= TARGET_REPS;
    const statusText = w.reps === 0 ? 'Новое' : isDone ? 'Изучено ✓' : 'На повторении';

    const li = document.createElement('li');
    li.className = 'word-item';
    li.innerHTML = `
      <div><strong>${w.en}</strong> — ${w.ru}</div>
      <div>
        <span class="status-pill ${isDone ? 'done' : ''}">${statusText}</span>
        <button class="delete-btn" type="button">✕</button>
      </div>
    `;

    li.querySelector('.delete-btn').addEventListener('click', () => deleteWord(w.id));
    list.appendChild(li);
  });
}

function addWord(e) {
  e.preventDefault();
  const en = document.getElementById('enInput').value.trim();
  const ru = document.getElementById('ruInput').value.trim();
  if (!en || !ru) return;

  words.unshift({ id: Date.now(), en, ru, reps: 0 });
  saveData();
  e.target.reset();
  renderDict();
}

function deleteWord(id) {
  words = words.filter(w => w.id !== id);
  saveData();
  renderDict();
}

function resetProgress() {
  if (!confirm('Сбросить прогресс и перезагрузить базовый словарь из words.json?')) return;
  localStorage.removeItem(STORAGE_KEY);
  localStorage.removeItem(DAILY_KEY);
  initApp().then(renderDict);
}

// Привязка всех обработчиков событий после загрузки страницы
document.getElementById('logoBtn').addEventListener('click', () => showScreen('home'));
document.getElementById('backHomeBtn').addEventListener('click', () => showScreen('home'));
document.getElementById('btnNewWords').addEventListener('click', () => startCards('new'));
document.getElementById('btnRepeatWords').addEventListener('click', () => startCards('repeat'));
document.getElementById('btnQuiz').addEventListener('click', startQuiz);
document.getElementById('btnDict').addEventListener('click', () => showScreen('dict'));
document.getElementById('flashcardBox').addEventListener('click', flipCard);
document.getElementById('btnDontKnow').addEventListener('click', () => nextCard(false));
document.getElementById('btnKnow').addEventListener('click', () => nextCard(true));
document.getElementById('addWordForm').addEventListener('submit', addWord);
document.getElementById('btnReset').addEventListener('click', resetProgress);

initApp();
