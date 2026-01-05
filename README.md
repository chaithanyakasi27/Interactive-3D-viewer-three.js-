# 🛸 Interactive 3D Viewer (Three.js)

An interactive **3D web viewer** built using **Three.js**, allowing users to **rotate, zoom, and explore** a high-quality GLTF 3D model in real time. This project demonstrates modern WebGL rendering, lighting, shadows, and camera controls suitable for portfolio and production use.

---

## 🚀 Features

- 🎮 **Interactive Controls**
  - Rotate, zoom, and orbit around the 3D model
  - Smooth damping using `OrbitControls`
- 🧱 **GLTF Model Loading**
  - Efficient loading via `GLTFLoader`
  - Supports textured, production-ready assets
- 💡 **Realistic Lighting & Shadows**
  - SpotLight with soft shadow mapping
  - Ground plane with shadow reception
- 🖥️ **High-Quality Rendering**
  - Anti-aliasing enabled
  - sRGB color space
  - Device-pixel-ratio aware
- 📱 **Responsive Design**
  - Auto-resizes on window resize
- ⏳ **Loading Experience**
  - Full-screen loading indicator while assets load

---

## 🛠️ Tech Stack

- Three.js
- WebGL
- GLTF / GLB
- JavaScript (ES Modules)
- HTML5 & CSS3

---

## 📁 Project Structure

```
project-root/
│
├── index.html
├── main.js
├── public/
│   ├── index.css
│   ├── 3D Model/
│   │   ├── scene.gltf
│   │   ├── textures/
│   │   └── ...
│
└── README.md
```

---

## ⚙️ How It Works

1. Initializes a Three.js scene, camera, and renderer
2. Adds a ground plane and spotlight with shadows
3. Loads the GLTF model using `GLTFLoader`
4. Enables `OrbitControls` for user interaction
5. Continuously renders the scene using an animation loop

---

## ▶️ Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/threejs-3d-viewer.git
cd threejs-3d-viewer
```

### 2. Run a Local Server
```bash
python -m http.server
```
or
```bash
npx serve
```

### 3. Open in Browser
```
http://localhost:8000
```

---

## 🎮 User Controls

| Action | Control |
|------|--------|
| Rotate | Left Mouse Drag |
| Zoom | Mouse Scroll |
| Orbit | Click + Drag |
| Pan | Disabled |

---

## 📌 Use Cases

- Interactive 3D product viewers
- Game and film asset previews
- Generative AI → 3D pipelines
- WebGL / Three.js portfolio demos

---

## 🔮 Future Enhancements

- HDRI environment lighting
- Auto-centering & scaling for arbitrary models
- UI controls for materials & lights
- Mobile gesture support
- WebXR / AR integration

---

## 👤 Author

**Chaithanya Kasireddy**  
3D Graphics • Generative AI • WebGL • Three.js
