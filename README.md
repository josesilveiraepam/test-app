# 🎯 Quiz CLI

![Node.js](https://img.shields.io/badge/Node.js-18%2B-339933?logo=node.js&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

An interactive command-line quiz game built with Node.js for practicing JavaScript, Node.js fundamentals, and general programming concepts. Quiz CLI uses only built-in Node.js modules—no external dependencies required. 🎉

## Table of Contents

- [Features](#features)
- [Prerequisites](#prerequisites)
- [Installation & Running](#installation--running)
- [How to Play](#how-to-play)
- [Project Structure](#project-structure)
- [How to Add New Questions](#how-to-add-new-questions)
- [Testing](#testing)
- [Contributing](#contributing)
- [Educational Context](#educational-context)
- [License](#license)

## Features

- 📚 Choose from multiple quiz categories
- 🔢 Select how many questions to answer
- ✅ Multiple-choice questions with instant scoring
- 💡 Answer explanations after each question
- 📊 Final score summary with missed-question review
- 🔁 Replay support to try again
- 🎨 Colorized terminal output for a friendlier CLI experience
- 🧠 Built entirely with Node.js built-ins and ES Modules

## Prerequisites

- **Node.js 18.0.0 or newer**
- **npm** (comes bundled with Node.js)
- A terminal that supports ANSI colors is recommended

## Installation & Running

### 1) Clone the repository

```bash
git clone https://github.com/josesilveiraepam/test-app.git
cd test-app
```

### 2) Install dependencies

There are no external dependencies to install. The project uses only Node.js built-in modules, so you can run it immediately after cloning.

### 3) Start the quiz

```bash
npm start
```

Or run the entry point directly:

```bash
node index.js
```

## How to Play

1. Launch the app.
2. Choose a quiz category from the menu.
3. Choose how many questions you want to answer.
4. Read each question carefully and enter the number of your selected answer.
5. After each answer, the game shows whether you were correct and displays an explanation.
6. At the end, review your score and any missed questions.
7. Choose whether to play again.

### CLI Experience

- The app clears the screen and displays a welcome banner.
- You navigate menus by entering numbers.
- Between questions, the game waits for Enter so you can read the feedback.
- Final results include a performance message and a review section for incorrect answers.

## Project Structure

```text
.
├── data/
│   └── questions.json       # Quiz data grouped by category
├── src/
│   ├── colors.js            # ANSI color/styling helpers
│   ├── input.js             # Readline-based input utilities
│   └── quiz.js              # Core quiz class and game logic
├── index.js                 # Application entry point
└── package.json             # Project metadata and scripts
```

### What each file does

- **`index.js`**: Loads the question data, handles the main game loop, and coordinates the quiz flow.
- **`src/quiz.js`**: Contains the `Quiz` class, scoring logic, progress display, and results summary.
- **`src/input.js`**: Wraps Node's `readline` API with promise-based helpers for prompts and menu selection.
- **`src/colors.js`**: Provides ANSI color helpers for styled terminal output.
- **`data/questions.json`**: Stores quiz categories, questions, answer indexes, and explanations.

## How to Add New Questions

Questions are stored in `data/questions.json` using the following structure:

```json
{
  "categories": {
    "categoryId": {
      "name": "Category Display Name",
      "questions": [
        {
          "question": "Your question here?",
          "options": ["Option A", "Option B", "Option C", "Option D"],
          "answer": 2,
          "explanation": "Why this answer is correct."
        }
      ]
    }
  }
}
```

### Field details

- **`categories`**: Top-level object containing all quiz categories.
- **Category key**: Internal identifier, such as `javascript`, `nodejs`, or `general`.
- **`name`**: Human-readable category title shown in the CLI.
- **`questions`**: Array of question objects.
- **`question`**: The question text.
- **`options`**: Array of multiple-choice options.
- **`answer`**: Zero-based index of the correct option.
- **`explanation`**: Short explanation shown after answering.

### Adding your own question

1. Open `data/questions.json`.
2. Add a question object to an existing category, or create a new category.
3. Make sure `answer` matches the index of the correct option in `options`.
4. Save the file and run the quiz again.

## Testing

This project uses Node's built-in test runner.

```bash
npm test
```

That command runs:

```bash
node --test
```

If you add tests, place them using Node's standard test conventions so they are discovered automatically.

## Contributing

Contributions are welcome! 🙌

### Suggested workflow

1. Fork the repository.
2. Create a feature branch.
3. Make your changes.
4. Add or update tests if applicable.
5. Run `npm test`.
6. Submit a pull request.

### Contribution tips

- Keep the project dependency-free unless a strong reason exists to add packages.
- Preserve the educational, beginner-friendly nature of the codebase.
- Follow the existing ES Module style and clear naming conventions.

## Educational Context

Quiz CLI is intentionally designed as a learning project. It demonstrates core JavaScript and Node.js concepts in a practical, interactive app:

- ES Modules (`import` / `export`)
- `async` / `await` and Promises
- File I/O with `node:fs/promises`
- Terminal input with `readline`
- Classes and object-oriented programming
- Array methods such as `map`, `filter`, and `forEach`
- Destructuring assignments
- Template literals and string formatting
- Error handling and program flow control

This makes the project a helpful reference for anyone learning how to build command-line apps with modern JavaScript.

## License

This project is licensed under the MIT License. See the `package.json` for details.
