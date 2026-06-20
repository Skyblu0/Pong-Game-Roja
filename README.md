# 🎮 PONG GAME - Roja Edition

A modern, interactive Pong game built with HTML5 Canvas and vanilla JavaScript. Play against an intelligent AI opponent with adjustable difficulty levels.

## 🌐 Play Online

Visit: **[https://skyblu0.github.io/Pong-game-Roja/](https://skyblu0.github.io/Pong-game-Roja/)**

## ✨ Features

- **🖱️ Dual Controls**: Play using mouse movement or keyboard (Arrow Keys/W/S)
- **🤖 Smart AI**: Adjustable difficulty (Easy, Medium, Hard)
- **⏸️ Pause/Resume**: Pause the game anytime with the pause button or spacebar
- **🔊 Sound Effects**: Toggle sound effects on/off (paddle hits, wall bounces, scoring)
- **📊 Score Tracking**: Real-time score display for player and computer
- **📱 Responsive Design**: Works on desktop and mobile devices
- **🎯 Win Condition**: First to 11 points wins!

## 🕹️ How to Play

### Controls
- **Move Left Paddle**:
  - 🖱️ Move your mouse up and down
  - OR ⬆️⬇️ Use Arrow Keys
  - OR W/S keys

- **Pause Game**: 
  - Click "Pause" button
  - OR Press Spacebar

- **Adjust Difficulty**:
  - Click Easy, Medium, or Hard buttons
  - Affects AI opponent speed

### Game Rules
1. Player controls the left paddle (green)
2. Computer controls the right paddle (red)
3. Ball (gold) bounces between paddles
4. First to score 11 points wins
5. Hitting the ball at different paddle heights adds spin

## 🚀 Quick Start

### Play Online
No installation needed! Just visit the link above.

### Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/Skyblu0/Pong-game-Roja.git
   cd Pong-game-Roja
   ```

2. Open `index.html` in your web browser:
   ```bash
   # On macOS
   open index.html
   
   # On Windows
   start index.html
   
   # On Linux
   xdg-open index.html
   ```

3. Or start a local server:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   
   # Node.js (if you have http-server installed)
   http-server
   ```

Then visit `http://localhost:8000` in your browser.

## 🎨 Game Features Breakdown

### AI Difficulty Levels
- **Easy** (AI Speed: 2): Perfect for beginners
- **Medium** (AI Speed: 4): Balanced challenge
- **Hard** (AI Speed: 6): Expert level

### Sound Effects
- 🎵 **Paddle Hit**: 400Hz beep
- 🎵 **Wall Bounce**: 300Hz beep
- 🎵 **Scoring**: 600Hz beep

All sounds can be toggled on/off with the sound effects checkbox.

## 📁 File Structure

```
Pong-game-Roja/
├── index.html      # Main game file (HTML + CSS + JavaScript)
└── README.md       # This file
```

## 🛠️ Technical Details

- **Language**: HTML5, CSS3, JavaScript (Vanilla - no frameworks)
- **Graphics**: HTML5 Canvas
- **Audio**: Web Audio API
- **Responsive**: CSS Media Queries for mobile support
- **Performance**: 60 FPS game loop using `requestAnimationFrame`

## 🎮 Game Mechanics

### Collision Detection
- Ball bounces off top and bottom walls
- Ball bounces off both paddles
- Ball adds spin based on paddle hit location
- Score increases when ball passes opponent's paddle

### Physics
- Ball speed: 5px per frame
- Paddle speed: 6px per frame (adjustable with AI difficulty)
- Ball spin multiplier: 0.05x paddle collision delta

## 📱 Browser Compatibility

- Chrome/Edge (v90+)
- Firefox (v88+)
- Safari (v14+)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🐛 Known Limitations

- Sound effects may not work on some mobile browsers without user interaction
- Performance may vary on older devices

## 🤝 Contributing

Feel free to fork this project and submit pull requests with improvements!

### Ideas for Enhancement
- [ ] Multiplayer mode (two players on same keyboard)
- [ ] Power-ups and special abilities
- [ ] Leaderboard with score tracking
- [ ] Different game modes
- [ ] Custom themes and color schemes
- [ ] Touch/swipe controls for mobile
- [ ] Ball speed progression
- [ ] Sound effects library

## 📄 License

This project is open source and available under the MIT License.

## 👨‍💻 Created By

**Skyblu0** - GitHub: [@Skyblu0](https://github.com/Skyblu0)

## 🎉 Enjoy the Game!

Have fun playing Pong! If you enjoy it, please give it a ⭐ on GitHub.

---

**Last Updated**: June 2026
**Version**: 1.0.0 - Roja Edition