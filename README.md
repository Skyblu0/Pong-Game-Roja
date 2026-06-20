# 🎮 PONG GAME - Roja Enhanced Edition

> A modern, feature-rich Pong game with multiplayer, power-ups, multiple themes, and AI opponents!

![Version](https://img.shields.io/badge/version-2.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-active-success)

## 🌐 Play Online

**[🎮 Play the Game Now!](https://skyblu0.github.io/Pong-game-Roja/)**

---

## ✨ Features

### 🎮 Game Modes
- **🤖 vs AI** - Challenge the computer with adjustable difficulty
- **👥 2 Players** - Local multiplayer on same keyboard
- **💥 Survival** - Intense mode where ball gets faster over time

### 🎮 Controls & Input
- **🖱️ Mouse Control** - Move your paddle by moving the mouse
- **⌨️ Keyboard** - Arrow Keys or W/S for player movement
- **📱 Touch Support** - Play on mobile devices with touch controls
- **⏸️ Pause/Resume** - Press Spacebar or click pause button

### ⚡ Power-Up System
- **🐢 Slow Ball** - Reduces ball speed temporarily
- **⚡ Speed Ball** - Increases ball speed temporarily
- **📏 Expand Paddle** - Grow your paddle for easier hits
- **📉 Shrink Opponent** - Reduce opponent's paddle size

### 🎨 Customization
- **🌙 Dark Theme** - Classic dark blue gradient
- **✨ Neon Theme** - High-contrast neon style
- **🌅 Sunset Theme** - Warm sunset colors
- **🌊 Ocean Theme** - Cool ocean blue tones

### 🎯 Difficulty Levels
- **Easy** (AI Speed: 2) - Perfect for beginners
- **Medium** (AI Speed: 4) - Balanced challenge
- **Hard** (AI Speed: 6) - Expert level

### 🎵 Audio & Sound
- Toggle-able sound effects
- Different sounds for:
  - Paddle hits (400Hz beep)
  - Wall bounces (300Hz beep)
  - Scoring (600Hz beep)
  - Power-ups (800Hz beep)

---

## 🕹️ How to Play

### Game Rules
1. **Objective**: Be the first to score 11 points
2. **Player 1** controls the **left paddle (green)**
3. **Player 2/AI** controls the **right paddle (red)**
4. **Ball** (gold) bounces between paddles and walls
5. **Spin mechanic**: Hit the ball at different paddle heights for varied trajectories
6. **Scoring**: Point awarded when opponent misses the ball

### Control Schemes

#### vs AI Mode
```
🖱️ Mouse Movement  → Move paddle up/down
⬆️⬇️ Arrow Keys    → Move paddle up/down
W/S Keys          → Move paddle up/down
SPACEBAR          → Pause/Resume
```

#### 2 Player Mode
```
Player 1:
  ⬆️ Arrow Up / W  → Move up
  ⬇️ Arrow Down / S → Move down

Player 2:
  ⬆️ Arrow Up      → Move up
  ⬇️ Arrow Down    → Move down

SPACEBAR          → Pause/Resume
```

#### Mobile/Touch
```
👆 Swipe Up       → Move paddle up
👆 Swipe Down     → Move paddle down
```

### Power-Ups
Power-ups randomly appear on the canvas and bounce around. Collect them with your paddle for special effects:

| Power-Up | Effect | Duration |
|----------|--------|----------|
| 🐢 Slow Ball | Reduce ball speed | 3 seconds |
| ⚡ Speed Ball | Increase ball speed | 3 seconds |
| 📏 Expand | Grow your paddle | 4 seconds |
| 📉 Shrink | Shrink opponent paddle | 4 seconds |

---

## 🚀 Getting Started

### Play Online (No Installation)
Simply visit: **https://skyblu0.github.io/Pong-game-Roja/**

### Run Locally

#### Clone the Repository
```bash
git clone https://github.com/Skyblu0/Pong-game-Roja.git
cd Pong-game-Roja
```

#### Open in Browser
```bash
# macOS
open index.html

# Windows
start index.html

# Linux
xdg-open index.html
```

#### Start a Local Server
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000

# Node.js (if http-server is installed)
http-server
```

Then visit: `http://localhost:8000`

---

## 📁 Project Structure

```
Pong-game-Roja/
├── index.html          # Main game file (HTML + CSS + JavaScript)
├── README.md           # This file
├── .gitignore         # Git ignore rules
└── LICENSE            # MIT License
```

---

## 🛠️ Technical Details

### Architecture
- **Single Page Application** - One HTML file with embedded CSS and JavaScript
- **No Dependencies** - Pure vanilla JavaScript, no frameworks required
- **Responsive Design** - Works on desktop, tablet, and mobile

### Technology Stack
- **HTML5** - Canvas API for graphics
- **CSS3** - Styling and animations
- **JavaScript (ES6)** - Game logic and physics

### Performance
- **60 FPS** - Smooth gameplay using `requestAnimationFrame`
- **Optimized Rendering** - Efficient canvas drawing
- **Touch Optimized** - Touch events for mobile devices

### Game Physics
- **Ball Speed** - Base: 5px/frame (increases in survival mode)
- **Paddle Speed** - 6px/frame (adjustable with difficulty)
- **Ball Spin** - 0.05x multiplier based on paddle impact location
- **Collision Detection** - AABB (Axis-Aligned Bounding Box)

### Power-Up System
- **Spawn Rate** - ~2% chance per frame when enabled
- **Duration** - 3-4 seconds depending on type
- **Stacking** - Multiple effects can stack on same paddle
- **Visual Feedback** - Colored circles with different hues

### Audio Engine
- **Web Audio API** - Dynamic sound generation using oscillators
- **No External Audio Files** - Procedurally generated sounds
- **Toggle-able** - Can be disabled for silent play

---

## 🎨 Customization Guide

### Modify Game Constants
Edit these values in the `<script>` section to customize gameplay:

```javascript
const paddleHeight = 80;        // Paddle size
const paddleWidth = 10;         // Paddle thickness
const ballSize = 8;             // Ball radius
const baseballSpeed = 5;        // Starting ball speed
const maxScore = 11;            // Winning score
```

### Change Colors
Modify color values in the game drawing functions:

```javascript
// Player paddle (green)
ctx.fillStyle = '#4CAF50';

// Computer paddle (red)
ctx.fillStyle = '#FF6B6B';

// Ball (gold)
ctx.fillStyle = '#FFD700';
```

### Add New Themes
Edit the theme styles in the `<style>` section:

```css
body.theme-custom {
    background: linear-gradient(135deg, #color1 0%, #color2 100%);
}
```

### Adjust Difficulty
Modify the AI speed for different difficulty levels:

```javascript
const aiDifficulty = 4; // Easy: 2, Medium: 4, Hard: 6
```

---

## 🐛 Troubleshooting

### Sound Not Working
- Check browser permissions for audio
- Some mobile browsers require user interaction before playing sounds
- Try toggling the sound option on/off

### Touch Controls Not Responding
- Ensure you're using a touch-enabled device
- Try refreshing the page
- Clear browser cache if issues persist

### Game Running Slow
- Close other browser tabs
- Reduce browser extensions
- Try a different browser

### Power-ups Not Appearing
- Enable power-ups in the toggle menu
- They appear randomly during gameplay
- Power-up spawn rate is ~2% per frame

### Multiplayer Controls Not Working
- Ensure you're in "2 Players" mode
- Player 2 uses Arrow Keys (not mouse)
- Both players use keyboard for 2-player mode

---

## 📊 Game Statistics

- **Total Code** - ~850 lines (HTML + CSS + JS)
- **Game Modes** - 3
- **Themes** - 4
- **Power-up Types** - 4
- **Difficulty Levels** - 3
- **Supported Platforms** - Desktop, Tablet, Mobile

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

### Ideas for Enhancement
- [ ] Leaderboard with local storage
- [ ] Achievement system
- [ ] Different ball designs/skins
- [ ] Background music
- [ ] Particle effects
- [ ] Replay/recording system
- [ ] Network multiplayer
- [ ] Mobile app version
- [ ] Dark mode toggle
- [ ] Customizable controls
- [ ] Combo system
- [ ] Difficulty progression

### How to Contribute
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Make your changes
4. Commit (`git commit -m 'Add YourFeature'`)
5. Push to the branch (`git push origin feature/YourFeature`)
6. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

```
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction...
```

---

## 🎮 Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Pause/Resume |
| `↑` / `W` | Move Paddle Up |
| `↓` / `S` | Move Paddle Down |
| Mouse | Move Paddle (vs AI mode) |

---

## 📱 Browser Support

| Browser | Support | Version |
|---------|---------|---------|
| Chrome | ✅ Full | 90+ |
| Firefox | ✅ Full | 88+ |
| Safari | ✅ Full | 14+ |
| Edge | ✅ Full | 90+ |
| Mobile Safari | ✅ Full | 14+ |
| Chrome Mobile | ✅ Full | 90+ |

---

## 🎯 Roadmap

### Version 2.1 (Planned)
- [ ] Leaderboard system
- [ ] Achievement badges
- [ ] Particle effects
- [ ] Ball trails

### Version 2.5 (Future)
- [ ] Network multiplayer
- [ ] Replay system
- [ ] Custom ball skins
- [ ] Background music

### Version 3.0 (Long-term)
- [ ] Mobile app
- [ ] Battle royale mode
- [ ] Power-up customization
- [ ] Level editor

---

## 👨‍💻 Creator

**Skyblu0** ⭐

- GitHub: [@Skyblu0](https://github.com/Skyblu0)
- Repository: [Pong-game-Roja](https://github.com/Skyblu0/Pong-game-Roja)

---

## 🎉 Final Notes

Thank you for playing **Pong Game - Roja Enhanced Edition**! 

### Have Fun! 🎮
- Challenge yourself on different difficulty levels
- Experiment with all 4 themes
- Try multiplayer mode with friends
- Master the power-up system
- Push your score to new heights in survival mode

### Support
If you enjoy the game:
- ⭐ Star the repository
- 🔄 Share with friends
- 💬 Provide feedback
- 🐛 Report bugs

---

## 📞 Support & Feedback

Found a bug? Have a suggestion? Open an issue on GitHub!

**Issues**: [GitHub Issues](https://github.com/Skyblu0/Pong-game-Roja/issues)

---

**Last Updated**: June 2026 | **Version**: 2.0.0 - Roja Enhanced Edition ✨