<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Study Flashcard Creator</title>
<style>
  * {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: system-ui, -apple-system, sans-serif;
  }

  body {
    background-color: #f4f6f9;
    color: #333;
    display: flex;
    justify-content: center;
    padding: 40px 20px;
  }

  .container {
    width: 100%;
    max-width: 500px;
    text-align: center;
  }

  h1 {
    margin-bottom: 20px;
    color: #1e293b;
  }

  /* Form */
  .card-form {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-bottom: 30px;
  }

  .card-form input {
    padding: 12px;
    border: 1px solid #cbd5e1;
    border-radius: 8px;
    font-size: 16px;
  }

  button {
    padding: 12px 16px;
    border: none;
    border-radius: 8px;
    background-color: #2563eb;
    color: white;
    font-size: 15px;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 0.2s;
  }

  button:hover:not(:disabled) {
    background-color: #1d4ed8;
  }

  button:disabled {
    background-color: #94a3b8;
    cursor: not-allowed;
  }

  button.danger {
    background-color: #dc2626;
  }

  button.danger:hover:not(:disabled) {
    background-color: #b91c1c;
  }

  /* 3D Flip Card */
  .flashcard-wrapper {
    perspective: 1000px;
    margin-bottom: 20px;
  }

  .flashcard {
    width: 100%;
    height: 240px;
    cursor: pointer;
    user-select: none;
  }

  .flashcard-inner {
    position: relative;
    width: 100%;
    height: 100%;
    text-align: center;
    transition: transform 0.5s;
    transform-style: preserve-3d;
  }

  .flashcard.flipped .flashcard-inner {
    transform: rotateY(180deg);
  }

  .flashcard-front,
  .flashcard-back {
    position: absolute;
    width: 100%;
    height: 100%;
    backface-visibility: hidden;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    border-radius: 12px;
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    font-size: 20px;
    overflow-y: auto;
  }

  .flashcard-front {
    background-color: #ffffff;
    color: #1e293b;
    border: 1px solid #e2e8f0;
  }

  .flashcard-back {
    background-color: #eff6ff;
    color: #1e3a8a;
    border: 1px solid #bfdbfe;
    transform: rotateY(180deg);
  }

  /* Controls */
  .controls {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 12px;
  }

  #card-counter {
    font-weight: 600;
    color: #475569;
  }

  .extra-controls {
    display: flex;
    gap: 10px;
    justify-content: center;
  }

  .extra-controls button {
    flex: 1;
  }
</style>
</head>
<body>
  <div class="container">
    <h1>Study Flashcards</h1>

    <!-- Add Card Form -->
    <form id="card-form" class="card-form">
      <input type="text" id="question-input" placeholder="Enter question or term..." required>
      <input type="text" id="answer-input" placeholder="Enter answer or definition..." required>
      <button type="submit">Add Flashcard</button>
    </form>

    <!-- Flashcard Display -->
    <div class="flashcard-wrapper">
      <div id="flashcard" class="flashcard">
        <div class="flashcard-inner">
          <div class="flashcard-front">
            <p id="card-question">No cards yet. Add one above!</p>
          </div>
          <div class="flashcard-back">
            <p id="card-answer">The answer will appear here.</p>
          </div>
        </div>
      </div>
    </div>

    <!-- Controls -->
    <div class="controls">
      <button id="prev-btn" disabled>Previous</button>
      <span id="card-counter">0 / 0</span>
      <button id="next-btn" disabled>Next</button>
    </div>

    <div class="extra-controls">
      <button id="shuffle-btn" disabled>Shuffle Deck</button>
      <button id="delete-btn" class="danger" disabled>Delete Current</button>
    </div>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded', () => {
      // DOM Elements
      const cardForm = document.getElementById('card-form');
      const questionInput = document.getElementById('question-input');
      const answerInput = document.getElementById('answer-input');
      const flashcard = document.getElementById('flashcard');
      const cardQuestion = document.getElementById('card-question');
      const cardAnswer = document.getElementById('card-answer');
      const cardCounter = document.getElementById('card-counter');
      const prevBtn = document.getElementById('prev-btn');
      const nextBtn = document.getElementById('next-btn');
      const shuffleBtn = document.getElementById('shuffle-btn');
      const deleteBtn = document.getElementById('delete-btn');

      // Safe localStorage wrapper (CodePen iframes / private mode can block it)
      const storage = {
        get() {
          try {
            return JSON.parse(localStorage.getItem('studyFlashcards')) || [];
          } catch (err) {
            return [];
          }
        },
        set(data) {
          try {
            localStorage.setItem('studyFlashcards', JSON.stringify(data));
          } catch (err) {
            /* storage unavailable — cards just won't persist */
          }
        }
      };

      // State Management
      let cards = storage.get();
      let currentIndex = 0;

      // Save to localStorage
      function saveCards() {
        storage.set(cards);
      }

      // Render the active card and update UI controls
      function renderCard() {
        flashcard.classList.remove('flipped');

        if (cards.length === 0) {
          cardQuestion.textContent = 'No cards yet. Add one above!';
          cardAnswer.textContent = 'The answer will appear here.';
          cardCounter.textContent = '0 / 0';
          prevBtn.disabled = true;
          nextBtn.disabled = true;
          shuffleBtn.disabled = true;
          deleteBtn.disabled = true;
          return;
        }

        // Ensure index stays within valid bounds
        if (currentIndex >= cards.length) {
          currentIndex = cards.length - 1;
        }
        if (currentIndex < 0) {
          currentIndex = 0;
        }

        const currentCard = cards[currentIndex];
        cardQuestion.textContent = currentCard.question;
        cardAnswer.textContent = currentCard.answer;
        cardCounter.textContent = `${currentIndex + 1} / ${cards.length}`;

        prevBtn.disabled = currentIndex === 0;
        nextBtn.disabled = currentIndex === cards.length - 1;
        shuffleBtn.disabled = cards.length < 2;
        deleteBtn.disabled = false;
      }

      // Add new flashcard
      cardForm.addEventListener('submit', (e) => {
        e.preventDefault();

        const question = questionInput.value.trim();
        const answer = answerInput.value.trim();
        if (!question || !answer) return;

        cards.push({ question, answer });
        saveCards();
        currentIndex = cards.length - 1;

        questionInput.value = '';
        answerInput.value = '';
        questionInput.focus();

        renderCard();
      });

      // Flip card on click
      flashcard.addEventListener('click', () => {
        if (cards.length > 0) {
          flashcard.classList.toggle('flipped');
        }
      });

      // Navigate to previous card
      prevBtn.addEventListener('click', () => {
        if (currentIndex > 0) {
          currentIndex--;
          renderCard();
        }
      });

      // Navigate to next card
      nextBtn.addEventListener('click', () => {
        if (currentIndex < cards.length - 1) {
          currentIndex++;
          renderCard();
        }
      });

      // Fisher-Yates shuffle algorithm
      shuffleBtn.addEventListener('click', () => {
        if (cards.length < 2) return;

        for (let i = cards.length - 1; i > 0; i--) {
          const j = Math.floor(Math.random() * (i + 1));
          [cards[i], cards[j]] = [cards[j], cards[i]];
        }

        currentIndex = 0;
        saveCards();
        renderCard();
      });

      // Delete current card
      deleteBtn.addEventListener('click', () => {
        if (cards.length === 0) return;

        cards.splice(currentIndex, 1);
        saveCards();
        renderCard();
      });

      // Initial render
      renderCard();
    });
  </script>
</body>
</html>
