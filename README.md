# Magic Search

Magic Search is a fantasy-themed memory matching game built with React. Flip two cards at a time, find every matching pair, and track the number of turns used.

## Features

- 12-card board with 6 matching pairs
- Randomized card layout for every new game
- Turn counter
- Match detection with matched cards left face-up
- Temporary card-disable behavior while two cards are being compared
- New Game button
- Responsive four-column card grid

## Gameplay

1. Start a game or choose **New Game** to shuffle the cards.
2. Select a card to reveal its image.
3. Select a second card:
   - Matching cards remain revealed.
   - Non-matching cards flip back after a short delay.
4. Match all six pairs to finish the game.
5. The turn counter increases after each two-card attempt.

## Technology

- React 18
- React DOM 18
- Create React App
- JavaScript
- CSS

## Getting Started

### Prerequisites

- Node.js
- npm

### Installation

```bash
git clone https://github.com/Omoniyiv/Memory_game.git
cd Memory_game
npm install
```

### Run Locally

```bash
npm start
```

Open `http://localhost:3000` in a browser. The development server reloads the page when source files change.

## Available Scripts

### `npm start`

Runs the app in development mode.

### `npm test`

Starts the Create React App test runner in watch mode.

### `npm run build`

Creates an optimized production build in the `build` directory.

### `npm run eject`

Removes the Create React App build configuration. This is irreversible and is normally not needed.

## Project Structure

```text
Memory_game/
├── public/
│   └── img/                 # Card images and card cover
├── src/
│   ├── App.js               # Game state and matching logic
│   ├── App.css              # Main layout styles
│   ├── SingleCard.js        # Individual card component
│   ├── SingleCard.css       # Card flip styles
│   ├── index.js             # React entry point
│   └── index.css            # Global styles
├── package.json
└── package-lock.json
```

## Customization

To change the card set, update `cardImages` in `src/App.js` and place the matching image files in `public/img/`.

The card grid, colors, typography, and flip animation can be changed in:

- `src/App.css`
- `src/SingleCard.css`
- `src/index.css`

## Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push the branch and open a pull request.

## Author

[Omoniyiv](https://github.com/Omoniyiv)
