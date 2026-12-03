# HoloHand Physics Lab

**A webcam-powered 3D physics playground controlled entirely with your hands.**

HoloHand Physics Lab turns your webcam into a spatial input device. Use natural hand gestures to grab a virtual object, move it through a 3D scene, rotate it, zoom with both hands, and release it into a lightweight physics simulation.

The project explores accessible, controller-free interaction using browser-based computer vision and real-time 3D graphics.

## Features

- **Pinch-to-grab interaction:** bring your thumb and index finger together near the virtual object to pick it up.
- **Hand-follow movement:** move your hand to move the grabbed object through the scene.
- **Wrist rotation:** rotate your wrist while holding the object to change its orientation.
- **Two-hand zoom:** spread both hands apart to zoom in and bring them together to zoom out.
- **Physics-based release:** release the pinch to throw the object using its recent movement.
- **Gravity and bouncing:** the object responds to gravity and scene boundaries.
- **Mouse-wheel zoom:** explore the scene without a webcam.
- **Local-first vision:** hand landmarks are processed in the browser. No backend or API key is needed.

## Technology

| Component | Technology |
| --- | --- |
| Language | JavaScript, ES modules |
| 3D rendering | Three.js |
| Hand tracking | MediaPipe Tasks Vision |
| Development server and build | Vite |
| Runtime | Modern Chromium-based browser |

## Requirements

- Node.js 18 or newer
- npm
- Chrome or Microsoft Edge
- Webcam for gesture interaction
- A reasonably well-lit space with your hands visible

## Run locally

```bash
git clone https://github.com/alpnoire/holohand-physics-lab.git
cd holohand-physics-lab
npm install
npm run dev
```

Open the local URL printed by Vite and allow camera access. Webcam access is available on `localhost` or an HTTPS origin.

Create and preview a production build:

```bash
npm run build
npm run preview
```

## Controls

| Action | Input |
| --- | --- |
| Grab the object | Pinch thumb and index finger near it |
| Move the object | Move the pinched hand |
| Rotate the object | Twist your wrist while pinching |
| Zoom in | Move both hands farther apart |
| Zoom out | Bring both hands closer together |
| Throw / release | Separate thumb and index finger |
| Reset the object | Press `R` |
| Zoom without a camera | Scroll the mouse wheel |

## Project structure

```text
src/
  main.js           Application loop, hand input, zoom and interface
  handTracking.js   MediaPipe hand tracking
  gestureEngine.js  Landmark processing, pinch and wrist pose
  physicsWorld.js   Three.js scene and virtual-object physics
  styles.css        Interface styling
public/             Static assets and MediaPipe runtime files
scripts/
  setup.mjs         Asset setup used during installation
index.html          Application entry point
```

## How it works

1. The browser requests access to the webcam.
2. MediaPipe detects hand landmarks in each camera frame.
3. The gesture engine derives pinch state, palm position and wrist orientation.
4. The application maps those measurements into the 3D scene.
5. The physics simulation updates the object's movement, gravity, release velocity and collisions.
6. Three.js renders the scene in real time.

Camera frames and hand landmark processing stay on the user's device. MediaPipe model/runtime assets may be downloaded during setup.

## Tips and troubleshooting

- Use even lighting and keep your hands fully visible inside the camera frame.
- If pinch detection is unstable, move your hand slightly farther from the camera and avoid covering your fingertips.
- Use `localhost` or HTTPS if the browser blocks webcam access.
- Close other applications that may be using the webcam.
- This is an experimental interactive physics playground, not a general-purpose rigid-body simulation engine.

## Roadmap

- Improve depth-aware hand and object interaction.
- Add more virtual objects and material properties.
- Explore a dedicated rigid-body physics engine.
- Add experiments such as pendulums, collisions and particle systems.

## Credits and license

HoloHand Physics Lab is a physics-focused rework of the original HoloHand prototype. Original attribution to Tuba Khan and the MIT license are retained in the project materials.

Released under the MIT License. See [LICENSE](LICENSE).
