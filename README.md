# Knuckle Grove

A small browser game with Gorilla Tag style arm locomotion. Everything is in `index.html`; there is no build step (three.js loads from a CDN).

- **VR:** open the page over https in the headset's browser and press Enter VR. Swing your arms to move, right stick to turn, A or X to restart.
- **Desktop:** WASD, mouse, Space to jump, hold left/right click to plant a hand.
- **Phone:** left thumb runs, right thumb looks.

Run locally with `python3 -m http.server`, then open http://localhost:8000.
The movement settings are in the `T` object near the top of the script.
