# 🧩 Tic-Tac-Toe Game

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A modern, interactive Tic-Tac-Toe game built with React and Vite. This classic game features a clean UI, turn-based gameplay, and win/draw detection for two players.

## 🚀 Features

- 🎮 **Two-Player Gameplay**: Local multiplayer with alternating turns
- 🔄 **Game Reset**: Start a new game anytime
- ✅ **Score Tracking**: Keeps track of wins and draws
- 🧠 **Responsive Design**: Works on desktop and mobile devices
- 💡 **Winner Highlighting**: Visual feedback for winning combinations
- 🎯 **Game Logic**: Robust win and draw detection

## 🧱 Tech Stack

- **React 19** - Component-based UI framework
- **Vite** - Fast build tool and development server
- **JavaScript (ES6+)** - Game logic and state management
- **CSS3** - Styling and responsive design
- **HTML5** - Semantic markup

## 📸 Screenshots

![Tic-Tac-Toe Game Screenshot](https://via.placeholder.com/600x400?text=Add+Your+Screenshot+Here)

*Add a screenshot of your game here by replacing the placeholder image.*

## 🛠 Installation & Setup

### Prerequisites

- Node.js (version 16 or higher)
- npm or yarn

```bash
node --version
npm --version
```

### Run Locally

1. **Clone the repository**
   ```bash
   git clone https://github.com/ankurtyagi-dev/Tic-Tac-Toe-Project.git
   cd Tic-Tac-Toe-Project
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**

   Navigate to `http://localhost:5173` to play the game.

### Build for Production

```bash
npm run build
npm run preview
```

## 🔄 How to Play

1. The game starts with Player 1 (X) going first
2. Click on any empty square to place your mark
3. Players alternate turns
4. Get three marks in a row (horizontal, vertical, or diagonal) to win
5. If all squares are filled without a winner, it's a draw
6. Click the "Reset" button to start a new game

## 🧠 Game Logic

- **State Management**: Uses React hooks for game state
- **Win Detection**: Checks predefined winning combinations
- **Turn Management**: Alternates between X and O players
- **Draw Detection**: Triggers when board is full without a winner
- **Reset Functionality**: Clears board and resets scores

## 📁 Project Structure

```
Tic-Tac-Toe-Project/
├── public/
├── src/
│   ├── components/
│   │   ├── GameBoard.jsx
│   │   └── Player.jsx
│   ├── App.jsx
│   ├── GameOver.jsx
│   ├── Log.jsx
│   ├── index.css
│   └── index.jsx
├── winning-combinations.js
├── package.json
├── vite.config.js
└── README.md
```

## 🌟 Future Enhancements

- 🤖 Add AI opponent with difficulty levels
- 🎨 Enhanced animations and visual effects
- 📊 Persistent score tracking across sessions
- 🔊 Sound effects for moves and wins
- 📱 Improved mobile touch interactions
- 🌐 Multiplayer online functionality

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
