# quiz-cli

An interactive command-line quiz game for learning JavaScript and Node.js fundamentals.

## Overview

`quiz-cli` is a Node.js terminal application that lets you pick a quiz category, choose how many questions to answer, and review your score at the end. It is built as an educational example of modern JavaScript and Node.js concepts, including:

- ES modules (`import` / `export`)
- Async/await and Promises
- File system access
- Readline-based terminal input
- Classes and object-oriented programming
- Array methods and destructuring
- ANSI terminal colors

## Features

- Interactive category selection
- Choose between all questions, 3 questions, or 5 questions when available
- Randomized question order
- Immediate correct/incorrect feedback
- Explanations shown after each question when available
- Final score summary with performance message
- Review of missed questions
- No external runtime dependencies

## Requirements

- Node.js **18.0.0 or newer**
- A terminal capable of displaying ANSI colors

## Installation

1. Clone the repository.
2. Ensure you are using Node.js 18+.
3. Install dependencies:

   ```bash
   npm install
   ```

> Note: the current project does not declare external dependencies, so `npm install` will mainly create/update the lockfile if needed.

## Usage

Start the quiz game:

```bash
npm start
```

Or run the entry file directly:

```bash
node index.js
```

### Example Flow

1. Launch the app.
2. Select a category.
3. Choose how many questions to answer.
4. Press Enter to begin.
5. Answer each multiple-choice question by typing the option number.
6. Review your results and decide whether to play again.

### Example: Question Format

Questions are loaded from `data/questions.json` and follow this general structure:

```json
{
  "question": "What keyword is used to declare a constant in JavaScript?",
  "options": ["var", "let", "const", "define"],
  "answer": 2,
  "explanation": "The 'const' keyword declares a block-scoped constant that cannot be reassigned."
}
```

## Project Structure

```text
.
├── index.js               # Application entry point; loads questions and runs the quiz loop
├── package.json           # Project metadata and npm scripts
├── data/
│   └── questions.json     # Quiz categories and question data
└── src/
    ├── colors.js         # ANSI color helpers for terminal output
    ├── input.js          # Readline helpers for prompts and selections
    └── quiz.js           # Quiz class and scoring/game logic
```

## Data Format

`data/questions.json` contains a `categories` object. Each category includes:

- `name`: human-readable category name
- `questions`: array of question objects

Each question object includes:

- `question`: prompt text
- `options`: array of answer choices
- `answer`: zero-based index of the correct option
- `explanation`: optional explanation shown after answering

## Scripts

Defined in `package.json`:

- `npm start` — run the quiz CLI
- `npm test` — run the built-in Node test runner (`node --test`)

## License

MIT

## Metadata

- **Name:** `quiz-cli`
- **Version:** `1.0.0`
- **Description:** An interactive command-line quiz game for learning JavaScript
- **Keywords:** cli, quiz, game, educational
- **Author:** Not specified in `package.json`
- **Repository:** `josesilveiraepam/test-app`
