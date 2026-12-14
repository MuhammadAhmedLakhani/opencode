# Project live link --> https://opencode-ai-quiz-app.vercel.app/
# AI & LLM Fundamentals Quiz

A timed multiple-choice quiz created for the MA Academy student community. It covers basic artificial intelligence and large language model concepts in a clean, professional format.

The project uses plain HTML, CSS and JavaScript. There are no frameworks, build tools, external fonts or third-party dependencies.

## Folder structure

```text
ai-quiz-app/
├── index.html          Page structure and content
├── css/
│   └── styles.css      Theme, layout and responsive styles
├── js/
│   └── quiz.js         Questions, timer, scoring and review logic
└── README.md           Project documentation
```

## Running the quiz

Open `index.html` in a modern web browser. No installation or local server is required, and the quiz works offline.

For development, you can also serve the folder locally:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Features

- 15 multiple-choice questions on AI and LLM fundamentals
- One question per screen with Previous/Next navigation
- 40-second timer per question with a visual warning in the final 10 seconds
- Automatic forwarding when time runs out; the final question auto-submits the quiz
- Validation when trying to continue without answering
- Final score with correct, incorrect and total counts
- Detailed review of missed questions with the student's answer and the correct answer
- Expandable review of correctly answered questions
- Retake option that resets the quiz and timer
- Responsive layout for desktop, tablet and small mobile screens
- Keyboard-friendly controls, visible focus states and screen-reader labels

## Editing the questions

All quiz content is stored in the `questions` array in `js/quiz.js`:

```js
{
  question: 'What does "AI" stand for?',
  options: [
    'Automated Information',
    'Advanced Integration',
    'Artificial Intelligence',
    'Applied Intelligence'
  ],
  answer: 2
}
```

The `answer` value is the zero-based index of the correct option. For example, `2` refers to the third option. The question count on the start screen and throughout the quiz updates automatically when questions are added or removed.

## Timer and scoring

- Each question receives 40 seconds.
- If time expires, the question is recorded as unanswered and the quiz moves forward.
- If an option was already selected, that answer is kept and scored.
- Missing a question, including by timeout, counts as incorrect.
- The result screen shows the percentage score, correct/incorrect totals, and a full answer review.

## Browser support

The quiz is designed for current versions of Chrome, Edge, Firefox and Safari. It does not store results or send any data anywhere.
