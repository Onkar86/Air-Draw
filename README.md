# Air Draw 🎨✋

A single-file, highly interactive HTML5 canvas real-time collaborative air drawing game. Air Draw uses computer vision to track your hand gestures via your webcam and lets you draw on the screen just by moving your finger in the air. Connect with friends and draw on the same canvas in real-time with zero server latency, thanks to WebRTC peer-to-peer syncing!

## Features 🚀
- **Hand Gesture Recognition**: Built with MediaPipe Hands. Uses the index finger for drawing and open palm for pausing.
- **Advanced Smoothing Filters**: Employs mathematical smoothing (Kalman 1D, Double Exponential, SMA) to ensure perfectly smooth curves even with jittery webcam input.
- **Real-Time Multiplayer**: Powered by PeerJS, offering seamless peer-to-peer drawing synchronization.
- **Glassmorphic UI**: A beautiful, dark-mode, modern interface built with premium CSS.
- **No Build Step**: Runs completely client-side in a single `index.html` file using CDNs.

## How It Works 🛠️
1. **Camera Input**: The app captures your webcam feed.
2. **Gesture Parsing**: MediaPipe analyzes the video frames to detect hand landmarks.
    - *Draw Mode*: Point your index finger up, and keep other fingers closed.
    - *Pause Mode*: Open your hand (all fingers up).
3. **Rendering Pipeline**: The raw finger coordinates are passed through multiple smoothing algorithms to calculate a bezier curve path, which is then drawn onto the HTML5 Canvas.
4. **Peer Synchronization**: When another user connects via your unique Peer ID, your strokes and cursor movements are relayed over a WebRTC data channel. 

## Getting Started 💻
Since there is no build step, getting started is incredibly simple:

1. Clone the repository:
   ```bash
   git clone https://github.com/Onkar86/Air-Draw.git
   ```
2. Open `index.html` in any modern web browser (Chrome or Edge recommended).
3. Allow camera permissions when prompted.
4. Start drawing!

To play with a friend:
1. One player copies their `Peer ID` and sends it to the other player.
2. The second player pastes the ID into the "Connect to Peer" input and hits connect.
3. Both players can now see each other's cursors and draw together!

## Technologies Used ⚙️
- **HTML5 Canvas**: High-performance drawing API.
- **MediaPipe Hands**: Lightweight, in-browser hand tracking.
- **PeerJS**: WebRTC abstraction for peer-to-peer data channels.
- **Vanilla JavaScript & CSS**: Zero dependencies or heavy frameworks.

## License 📄
This project is open-source and available under the MIT License.
