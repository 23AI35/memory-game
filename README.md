# MEMO·GRID — Memory Puzzle Game

A memory card matching game built with vanilla HTML, CSS, and JavaScript. Features neon aesthetics, particle effects, and multiple difficulty levels.

## 🎮 Live Demo

[**Play the Game Here**](http://my-memory-game-2026.s3-website-us-east-1.amazonaws.com)

> *Note: Update this URL with your actual S3 website endpoint if it changes.*

---

## ✨ Features

### 3 Difficulty Levels
* **Easy**: 4×3 grid (6 pairs)
* **Medium**: 4×4 grid (8 pairs)
* **Hard**: 6×5 grid (15 pairs)

### Game Mechanics
* Flip cards to find matching pairs
* Track moves, time, and matches
* Personal best time tracking per difficulty
* Card preview on Easy mode

### Visual Effects
* Cyberpunk neon theme with scanline overlay
* 3D card flip animations
* Particle effects on successful matches
* Shake animation for wrong matches
* Victory celebration screen

### Responsive Design
* Works on desktop, tablet, and mobile devices
* Adaptive card sizes based on screen width

---

## 🕹️ How to Play

1.  Click on any card to flip it and reveal the emoji.
2.  Click on a second card to find its match.
3.  If the cards match, they stay flipped.
4.  If they don't match, they flip back after a short delay.
5.  Match all pairs to win the game!
6.  Try to complete it in the fewest moves and fastest time.

---

## 🛠️ Technologies Used

* **HTML5** - Structure
* **CSS3** - Styling, animations, and effects
* **JavaScript (Vanilla)** - Game logic and interactivity
* **Google Fonts** - *Share Tech Mono* & *Orbitron* fonts

---

## 🚀 Deployment

This game is deployed on **AWS S3** as a static website.

### Deployment Steps
1.  Create an S3 bucket.
2.  Upload `memory-game.html` file.
3.  Enable static website hosting.
4.  Set bucket policy for public access.
5.  Access via the S3 website endpoint.

For detailed instructions, see the [AWS S3 Static Website Hosting Guide](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html).

---

## 💻 Local Development

To run this game locally:
1.  Clone the repository.
2.  Open `memory-game.html` in any modern web browser.
3.  **No build process or dependencies required!**

```bash
# Clone the repository
git clone [https://github.com/23AI35/memory-game.git](https://github.com/23AI35/memory-game.git)

# Navigate to the directory
cd memory-game

# Open the file
open memory-game.html
# or
start memory-game.html  # Windows
