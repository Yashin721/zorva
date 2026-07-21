# ZORVA Robotics — High-End 3D Website

Static GitHub Pages site using HTML, CSS, JavaScript, and a procedural Three.js robotic actuator.

## Deploy to GitHub Pages

1. Upload every file and the `assets` folder to the repository root.
2. Open **Settings → Pages**.
3. Select **Deploy from a branch**.
4. Select the main branch and `/root`.
5. Save.

## Local preview

ES modules should be served through a local server:

```bash
cd zorva-robotics-highend
python3 -m http.server 8000
```

Open `http://localhost:8000`.

## Replace before publishing

- `https://www.zorvarobotics.com/`
- `hello@zorvarobotics.com`
- Team names, biographies, and portraits
- Logo and favicon
- Project illustrations with real engineering images
- Privacy policy placeholder

The 3D model is generated in code, so there is no large `.glb` file to host.

## Scroll-animation update

- Removed the horizontal auto-scrolling capability banner.
- Added a second Three.js canvas inside the Engineering Sequence section.
- The robotic actuator remains visible in a sticky panel while the text advances.
- Scrolling controls:
  - camera orbit
  - complete assembly rotation
  - shoulder and elbow motion
  - forearm and end-effector motion
  - exploded component view
  - reassembly
  - stage labels: Define, Engineer, Prototype, Validate
- A static SVG fallback remains available when WebGL is unavailable.

## Humanoid assembly update

The second scroll scene now uses a separate Three.js scene and camera. A procedural humanoid assembles in stages:

1. Pelvis and central chassis
2. Torso, chest core, and head
3. Legs and arms
4. Backpack module, final alignment, and standing validation pose

The hero actuator remains unchanged.

## Full-body humanoid framing update

The Engineering Sequence scene now keeps the entire procedural humanoid visible
from head to toe throughout the scroll animation.

Changes:
- Wider story-camera field of view
- Greater camera distance during exploded assembly
- Reduced orbit range for a clear three-quarter full-body view
- Repositioned separated head, arms, legs, torso, pelvis, and backpack
- Dynamic camera framing for narrow canvases
- Increased sticky scene height on tablets
- Final pose stays centered above the complete platform and feet
