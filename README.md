# Guessing Game - Real-time Multiplayer

A real-time multiplayer guessing game built with Node.js, Express, and Socket.io.

## Features

- Real-time multiplayer gameplay
- Chat-like interface with system messages
- Game master controls for creating questions
- 60-second timer for each round
- Score tracking and player rotation
- Responsive design with gradient background
- No database required (in-memory storage)

## Installation

1. Install dependencies:
```bash
npm install
```

2. Start the server:
```bash
npm start
```


## How to Play

1. **Join the Game**: Enter your name and click "Join Session"
2. **First Player**: The first player to join becomes the game master
3. **Create Question**: The master creates a question and answer
4. **Start Game**: Master starts the game (requires at least 3 players)
5. **Guess**: Players have 3 attempts each to guess the answer
6. **Win**: First correct guess wins 10 points
7. **Rotate**: Master role rotates to the next player after each round

## Game Rules

- Minimum 3 players required to start
- Each player gets 3 guess attempts per round
- 60-second time limit per round
- Winner gets 10 points
- Master role rotates after each round
- Players cannot join during active games

## Project Structure

```
├── app.js                 # Main server file
├── package.json           # Dependencies and scripts
├── index.html            # Single HTML file with embedded CSS/JS
└── classes/              # Modular classes
    ├── Player.js         # Player management
    ├── Timer.js          # Game timer
    ├── Question.js       # Question/answer handling
    └── GameSession.js    # Game session management
```

## Technical Details

- **Backend**: Node.js with Express and Socket.io
- **Frontend**: Single HTML file with embedded CSS and JavaScript
- **Storage**: In-memory (no database)
- **Real-time**: Socket.io for live updates
- **Modular**: Clean class-based architecture

## Development

To run in development mode:
```bash
node app.js
```

The server will start on port 3000 by default.
