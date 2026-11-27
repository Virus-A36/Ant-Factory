# Ant | Factory Flight + Tech Lab

An interactive 3D web experience built with Three.js featuring two scroll-driven acts and Bengali/English (`বাং` / `EN`) language switching.

## Features

- **Factory Flight (`🏭 Factory`):** Scroll-controlled 3D camera flight across the campus — drone swarm, drone assembly factory, missile production hall, and R&D lab — with `DAY`, `DUSK`, and `NIGHT` lighting modes.
- **Tech Lab (`🛠 Tech Lab`):** Interactive 3D cutaway/exploded-view and step-by-step build explorer for 7 engineering modules:
  1. Drone
  2. Remote Control System
  3. 6-Axis Robot & Joint Actuator
  4. Electronics Board (Flight Controller PCB)
  5. Satellite
  6. Electric Motor
  7. Battery Pack

## Run Locally

Open `index.html` directly in any modern WebGL-enabled browser, or serve the folder with a static server:

```bash
npx serve .
```

## Deploy with GitHub Pages

1. Push this repository to GitHub on the `main` branch.
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Select branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. After a minute, your live site will be available at `https://<username>.github.io/<repo-name>/`.
