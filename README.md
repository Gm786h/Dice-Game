# Dicee — Two-Player Dice Game

A lightweight browser game where two players roll a die each and the higher roll wins. Built with plain HTML, CSS and JavaScript — no build step or dependencies.

## Features

- Two virtual players rolled at the same time with one click
- Random dice faces rendered from image assets (1–6)
- Instant result banner: **Player 1 wins**, **Player 2 wins**, or **Tie**
- Zero dependencies; runs directly from the file system

## Tech Stack

HTML5 · CSS3 · Vanilla JavaScript

## Getting Started

```bash
git clone https://github.com/Gm786h/Dice-Game.git
cd Dice-Game
```

Open `index.html` in any modern browser, or serve the folder locally:

```bash
npx serve .
```

## How to Play

1. Open the page.
2. Click **GO**.
3. Both dice update and the heading announces the winner.

## Project Structure

```text
Dice-Game/
├── index.html     # Page markup
├── styles.css     # Layout and styling
├── index.js       # Game logic (random rolls + winner check)
├── dice1.png … dice6.png
└── team.jpg, IMG2022….jpg   # Decorative images
```

## How It Works

`index.js` generates two random integers from 1–6 with `Math.floor(Math.random() * 6) + 1`, swaps each player's image to `dice{n}.png`, then compares the values to update the `<h1>` result.

## Roadmap

- Score tracking across rounds
- Roll animation
- Customisable player names

## License

No license file is included yet; add one (e.g. MIT) before reusing or redistributing this project.
