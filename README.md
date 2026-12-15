![banner img](docs/screenshots/banner.png)

# React Wordle App

A small word-guessing game in the style of Wordle. You try to guess a five-letter word, and each tile turns a color that tells you how close you are.

**Play it here:** https://r09521516.github.io/wordle/

## Features

- **Five-letter guessing**: type letters on your keyboard, use Backspace to delete one, and press Enter to check your guess once all five tiles are filled.
- **Color feedback** on every tile:
  - 🟩 **Green**: the letter is in the word and in the correct position.
  - 🟧 **Orange**: the letter is in the word but in a different position.
  - ⬜ **Gray**: the letter is not in the word.
- **Win state**: a green border appears around the board when all five letters are green.
- **TIMES** counts how many guesses you have made this round.
- **NEW GAME** picks a new random word and resets the board.
- **ANSWER** shows or hides the correct word.
- **Built-in help**: hover the ❔ icon at the bottom for a quick guide.
- **Mobile friendly**: the layout adapts to small screens, and tapping the tiles brings up the on-screen keyboard.
- **Dark mode**: follows your system's light or dark setting.
- **Word bank** of about 200 everyday English words, such as food, animals, and common verbs.

## Screenshots

**Start screen**: an empty board, ready for your first guess.

![Start screen](docs/screenshots/banner.png)

**A guess in progress**: `CRIME` after four guesses. `I` and `E` are in the right spots (green), `C` is in the word but in the wrong spot (orange), and `R` and `M` are not in the word (gray).

![Guess in progress](docs/screenshots/screenshot-ans-wrong.png)

**Solved**: `JUICE` on the first guess. All five tiles turn green and a green border appears around the board.

![Solved puzzle](docs/screenshots/screenshot-ans-right.png)

## Built with

- [React 18](https://react.dev/): UI and game state
- [Vite 5](https://vitejs.dev/): dev server and production build
- HTML + CSS: layout, tile colors, and responsive styling
- [Font Awesome](https://fontawesome.com/): icons
- [ESLint](https://eslint.org/): linting
- [gh-pages](https://github.com/tschaub/gh-pages): deployment to GitHub Pages

## Run locally

```bash
npm install
npm run dev       # start the dev server, then open http://localhost:5173/wordle/
npm run build     # production build in dist/
npm run deploy    # build and publish to GitHub Pages
```

## Contact

- Email: leihsu97@gmail.com
- Project link: https://github.com/r09521516/wordle

## Acknowledgments

- [Font Awesome](https://fontawesome.com/start)
