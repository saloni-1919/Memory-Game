# Fruit Memory Game

A tropical-themed browser memory game featuring colorful fruit cards, matching challenges, progressive combo scoring and local high scores. Originally developed as an educational web development project and subsequently redesigned.

**Live demo (after GitHub Pages deployment):** [Fruit Memory Game](https://saloni-1919.github.io/Memory-Game/)

## Features

- Three difficulty levels with shuffled fruit pairs.
- Timed challenges and relaxed play without a countdown.
- Score, moves, matching progress, accuracy and completion time.
- Combo bonuses, pause/resume and restart controls.
- Local high scores separated by difficulty and mode.
- Responsive layout, keyboard-operable cards and synthesized sound effects.

## Difficulty Levels

| Level | Cards | Pairs | Time limit |
| --- | ---: | ---: | ---: |
| Easy | 8 | 4 | 30 seconds |
| Medium | 16 | 8 | 60 seconds |
| Hard | 32 | 16 | 120 seconds |

## Scoring

A successful match earns 10 points multiplied by the current consecutive-match count, capped at 5×. Incorrect matches deduct 2 points (minimum score of zero) and reset the combo. Completed games qualify for local high scores.

## Technology Stack

HTML5, CSS3, vanilla JavaScript, SVG, Web Audio API and Local Storage.

## Project Structure

```text
Memory-Game/
├── index.html
├── style.css
├── game.js
├── foliage.svg
└── README.md
```

## Assets and Privacy

The tropical background uses locally authored SVG foliage and CSS gradients. Fruit cards use native Unicode emoji rendered by the device; their appearance varies across platforms. Sound effects are synthesized in the browser. No downloaded photographs, audio recordings, third-party fonts or external libraries are required. Nicknames and high scores remain in browser storage; there is no server-side leaderboard.

## Acknowledgments

Inspired by the classic memory matching game and developed from an educational project. The redesigned version does not use the previous image or audio files.

## Author

**Saloni Nathani**

[GitHub](https://github.com/saloni-1919) · [LinkedIn](https://www.linkedin.com/in/saloninathani) · [Portfolio](https://saloni-1919.github.io/saloni-portfolio/)
