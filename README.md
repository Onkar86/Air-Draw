# Air Draw ✋🎨

Air Draw is a web-based, real-time collaborative drawing application that allows users to paint on a digital canvas using natural hand gestures captured by their webcam. Leveraging advanced computer vision and peer-to-peer data channels, Air Draw enables zero-install, zero-server multiplayer collaboration directly in the web browser.

---

## Key Features

1. **Natural Hand Gesture Controls**
   * ☝️ **Draw Mode**: Extend only your index finger (other fingers folded) to write or draw.
   * 🖐️ **Hover / Pause Mode**: Open your palm (all fingers extended) to move your cursor around the canvas without drawing.
   * ✊ **Erase Mode**: Close your fist (all fingers folded) to activate the eraser (3x brush width).
   * **Visual Feedback**: The interface features a real-time gesture legend HUD that illuminates dynamically as you switch gestures.

2. **Advanced Landmark Smoothing Filters**
   Webcam gesture detection is naturally susceptible to coordinate jitter. Air Draw implements four custom-coded mathematical filters that you can toggle on-the-fly to refine your strokes:
   * **Raw**: Direct tracking inputs (no smoothing).
   * **Simple Moving Average (SMA)**: Running average of the last 5 coordinates.
   * **Double Exponential Smoothing**: Employs level and trend forecasting ($\alpha = 0.3, \beta = 0.1$) to predict and smooth curves.
   * **Kalman Filter (1D)**: Employs discrete state estimation with tuned process noise ($Q = 0.01$) and measurement noise ($R = 0.1$) to produce smooth, professional vector-like curves.

3. **Smooth Vector Drawing Engine**
   * Computes **C1 continuous quadratic Bezier curves** between subsequent midpoint-smoothed coordinates rather than drawing jagged line-to-line segments.
   * Implements a mirrored Picture-in-Picture (PiP) webcam feed overlayed with a custom skeleton tracking visualizer.
   * Transparent eraser mapping using HTML5 canvas `destination-out` compositing.
   * Responsive undo stack (Ctrl+Z) supporting up to 10 states via offscreen canvas buffering.

4. **Serverless Real-Time Collaboration**
   * Uses **PeerJS (WebRTC)** to connect clients directly. No drawing coordinates or strokes are ever sent to a database server.
   * Fully synchronized online peer counts, remote custom artist names, neon cursors, and global canvas actions (clearing and undoing).
   * Host rooms auto-generate an 8-character ID (`air-draw-room-[roomId]`) and sync canvas data to new peers on load.

---

## Tech Stack

* **Front-End**: Vanilla HTML5, CSS3 (Glassmorphic design system), Javascript (ES6)
* **Computer Vision**: MediaPipe Hands (Lite model)
* **Multiplayer**: PeerJS (WebRTC Data Channels)
* **Icons & Fonts**: Lucide Icons, Google Fonts (Outfit, JetBrains Mono)

---

## Installation & Local Execution

### Prerequisites
Make sure you have [Node.js](https://nodejs.org/) installed on your machine.

### Setup Instructions

1. Clone the repository:
   ```bash
   git clone https://github.com/Onkar86/Air-Draw.git
   cd Air-Draw
   ```

2. Install the local development server dependency:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open the application in your browser:
   * Navigate to `http://localhost:3000`
   * Grant webcam access when prompted.

---

## How It Works Under the Hood

### Gesture Classification
Fingers are classified as **Up** or **Down** by comparing the relative Y-coordinate of the finger's tip landmark against its PIP (Proximal Interphalangeal) joint landmark in the MediaPipe Hands skeleton output.
* **Index Finger**: `Landmark 8` (Tip) vs. `Landmark 6` (PIP)
* **Middle Finger**: `Landmark 12` (Tip) vs. `Landmark 10` (PIP)
* **Ring Finger**: `Landmark 16` (Tip) vs. `Landmark 14` (PIP)
* **Pinky Finger**: `Landmark 20` (Tip) vs. `Landmark 18` (PIP)

### Smoothing Mechanics (Kalman Filter 1D)
The Kalman Filter estimates the true position of the hand pointer by balancing the predicted state model against incoming webcam coordinate measurements:

$$\hat{x}_t = \hat{x}_{t-1} + K_t (z_t - \hat{x}_{t-1})$$

$$K_t = \frac{P_{t-1} + Q}{P_{t-1} + Q + R}$$

Where:
* $z_t$ is the raw coordinate measurement.
* $K_t$ is the Kalman gain.
* $Q$ is the process variance (system model uncertainty).
* $R$ is the measurement variance (sensor noise).
* $P_t$ is the updated error covariance.

---

## License
MIT License. Feel free to clone, modify, and distribute.
