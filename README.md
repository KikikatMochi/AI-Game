# 🎮 Spotify Snake - Arcade Music Game

A cyberpunk-themed snake game powered by your Spotify liked songs. Each album cover becomes a piece of food, and you score points by collecting them while the beat pulses around you.

## 🎵 Features

- **Spotify Integration**: Fetches your liked songs and album artwork
- **Dynamic BPM Pulsing**: Background pulses to the beat of current track
- **Cyberpunk UI**: Modern neon-themed interface
- **Touch/Finger Controls**: Swipe to move the snake (mobile optimized)
- **Arcade Mode**: Landscape orientation, Safari-ready
- **Score System**: Points increase as you consume more album covers
- **Game Over Animation**: Snake eyes turn XX when hitting walls

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3, Canvas API
- **Audio**: Web Audio API + Spotify SDK
- **Music API**: Spotify Web API
- **Game Engine**: Vanilla JavaScript

## 🚀 Getting Started

### Prerequisites
- Spotify Developer Account
- Spotify API Client ID & Secret
- Modern browser with Web Audio API support

### Installation

```bash
git clone https://github.com/KikikatMochi/AI-Game.git
cd AI-Game
# Install dependencies (if using build tools)
npm install
```

### Configuration

1. Create a `.env` file in the root directory:
```
SPOTIFY_CLIENT_ID=your_client_id
SPOTIFY_CLIENT_SECRET=your_client_secret
REDIRECT_URI=http://localhost:8000/callback
```

2. Open `index.html` in your browser or deploy to GitHub Pages

## 🎮 How to Play

1. **Authenticate**: Click to connect your Spotify account
2. **Control**: Use finger swipes (↑↓←→) to move the snake
3. **Collect**: Eat album covers to score points
4. **Music**: Current song plays while you play
5. **Game Over**: Snake dies when hitting walls (XX eyes)
6. **Restart**: Choose to play again or next song

## 📱 Controls

| Action | Control |
|--------|---------|
| Move Up | Swipe ↑ / Arrow Up |
| Move Down | Swipe ↓ / Arrow Down |
| Move Left | Swipe ← / Arrow Left |
| Move Right | Swipe → / Arrow Right |
| Pause | P Key |
| Restart | Space |

## 🎨 Game Elements

- **Snake**: Player-controlled entity
- **Food**: Album cover artwork from Spotify
- **Background**: Pulsates based on BPM
- **UI**: Neon cyberpunk theme with real-time stats
- **Score**: Points per album consumed

## 📊 Project Structure

```
.
├── index.html           # Main game entry point
├── css/
│   ├── style.css       # Cyberpunk UI styles
│   └── game.css        # Game canvas styles
├── js/
│   ├── main.js         # Game initialization
│   ├── snake.js        # Snake game logic
│   ├── spotify.js      # Spotify API handler
│   ├── audio.js        # Audio & BPM detection
│   └── ui.js           # UI components & animations
├── assets/
│   └── fonts/          # Cyberpunk fonts
└── README.md           # This file
```

## 🔐 Privacy & Security

- **Local Storage**: Song data cached locally
- **OAuth 2.0**: Secure Spotify authentication
- **No Data Upload**: Your data stays on your device

## 🎯 Future Enhancements

- [ ] Leaderboard system
- [ ] Multiplayer mode
- [ ] Custom snake skins
- [ ] Power-ups (slow-motion, speed-boost)
- [ ] Different difficulty levels
- [ ] Sound effects & haptic feedback
- [ ] Dark/Light theme toggle

## 📝 License

MIT License - Feel free to fork and modify!

## 👨‍💻 Author

[KikikatMochi](https://github.com/KikikatMochi)

---

**🎮 Ready to play? Open `index.html` in Safari or any modern browser!**
