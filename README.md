# Tandem-Wing eVTOL 3D Viewer

**Owner & Lead Developer:** Eng. Yousef Hosny Saad

A production-structured, fully procedural **Three.js (`r187` / WebGL2)** interactive 3D showcase and engineering inspection viewer for a **tandem-wing electric Vertical Takeoff and Landing (eVTOL)** aircraft. Every airframe surface, airfoil profile, ducted lift fan, canopy glaze, interior silhouette, terrain canyon, ocean swell, and PBR reflection map is generated procedurally in modular ES modules with zero external 3D model dependencies.

---

## Key Capabilities

### Procedural Tandem-Wing Airframe
- **Aerodynamic Airframe**: Lofted teardrop pearl-white fuselage (`#f2ede0`), bronze structural accents (`#b08d57`), dorsal fairing spine, ventral keel, and aft cooling louvers.
- **Tandem Wings & Winglets**: NACA cambered forward wing (`7.8 m` span) and wider swept rear main wing (`14.8 m` span, `~2×` front span) with physical circular fan cutouts, upturned conformal winglets, and dark composite wingtip bands.
- **8 Embedded Ducted Lift Fans**: 4 forward-wing and 4 rear-wing lift fans, each built with a dark grey top shroud lip, electric-blue (`#2f8cff`) inner venturi duct, central spinner hub, stator struts, and **10 curved twisted blades**. Adjacent fans counter-rotate (`CW` / `CCW`).
- **Tinted Canopy & Cabin Interior**: Smoked clearcoat wraparound windshield and panoramic side door windows framed by bronze B-pillars and roof ribs, revealing a 4-seat cabin and illuminated dual digital avionics screens.
- **Empennage, Thruster & Gear**: Swept T-tail vertical fin and horizontal stabilizer, 3-blade scimitar nose tractor propeller, nose wheel fairing, and retractable trailing-arm main landing-gear pods.
- **Navigation Lighting**: Port red (`625 nm`), starboard green (`525 nm`), and white tail anti-collision double-pulse strobe with synchronized emissive meshes and dynamic point lights.

### Dynamic Flight Simulation
- **Flight Regimes (`FlightController`)**: Smoothly eased state machine transitioning between **Hover**, **Transition**, and **Cruise**:
  - **Hover**: High-RPM lift fans, subtle hover bobbing and micro-pitch/roll attitude oscillation, extended landing gear.
  - **Transition**: Blended rotor-to-cruise aerodynamic pitch attitude and differential fan/tractor-propeller spooling.
  - **Cruise**: High-RPM nose tractor propeller, banked flight motion, automatic gear retraction, scrolling terrain/ocean/clouds, and 3 distant escort formation aircraft.

### Environments, Lighting & Rendering
- **4 Switchable Environments**:
  - **Studio**: Clean architectural apron with radial markings and soft contact shadow.
  - **Sky + Clouds**: Procedural gradient sky dome and scrolling billboard cloud deck.
  - **Ocean**: Animated Gerstner-inspired sea swell with a 512 px procedural mipmapped normal map.
  - **Terrain**: Procedural green canyon valley with carved river banks, snow-free rocky cliffs, and smooth water-plane intersection.
- **24-Hour Time-of-Day Curve**: Continuous sun elevation, directional color temperature, and hemisphere fill light curve from midnight through golden hour to solar noon.
- **Environment Reflections & Post-Processing**: Procedural `RoomEnvironment` PMREM reflections, configurable shadow maps, subtle selective bloom for navigation beacons, and FXAA antialiasing (with automatic software-WebGL detection fallback).
- **Quality & Export**: `Low`, `Medium`, `High`, and `Ultra` presets; instant PNG viewport screenshot capture; and **4K (`3840 × 2160`) offscreen render export** with optional transparent background.

### Inspection Tools & Bilingual UI
- **Visual Modes**: `Solid`, `Wireframe`, `X-Ray`, and `Edges` (`EdgesGeometry` structural outlines).
- **Camera Presets & Raycast Picking**: Smooth animated transitions across `3/4 Hero`, `Top-Down`, `Side`, `Front`, `Underside`, and `Cockpit` views; click any aircraft sub-assembly to highlight it and inspect its localized description.
- **Bilingual English / Arabic (`RTL`)**: Live language switch flipping document direction (`dir="ltr"` ↔ `dir="rtl"`), HUD typography, inspection badges, and the entire `lil-gui` control tree.

---

## Architecture & Folder Structure

The codebase follows strict separation of concerns. Modules communicate exclusively through a lightweight pub/sub `EventBus` and expose a uniform `init(context)`, `update(dt, elapsed)`, and `dispose()` lifecycle orchestrated by `Loop`.

```text
evtol-viewer/
├── index.html                    # Semantic viewport shell, HUD header, and metadata
├── package.json                  # Project manifest, scripts, and dependencies
├── vite.config.ts                # Vite configuration and asset handling
├── README.md                     # Project documentation
├── public/
│   └── textures/                 # Optional external texture overrides (disabled by default)
├── tests/
│   └── logic.test.js             # Node test suite for math, geometry, EventBus, lighting, & blending
└── src/
    ├── main.js                   # Composition root: instantiates & wires modules into Loop
    ├── config/
    │   ├── colors.js             # Authoritative aircraft, light, and environment palette
    │   ├── dimensions.js         # Single source of truth for airframe & fan geometry proportions
    │   └── settings.js           # Default viewer state, flight parameters, and quality tiers
    ├── core/
    │   ├── CameraManager.js      # PerspectiveCamera setup and resize updates
    │   ├── EventBus.js           # Decoupled pub/sub event bus
    │   ├── Loop.js               # THREE.Timer-based render loop & software-GL frame pacing
    │   ├── Renderer.js           # WebGLRenderer, ACESFilmic tone mapping, GPU/software detection
    │   ├── Resize.js             # Viewport resize listener
    │   └── SceneManager.js       # Scene graph, fog, and active root management
    ├── model/
    │   ├── Aircraft.js           # Named THREE.Group assembling all aircraft sub-systems
    │   ├── Canopy.js             # Tinted cockpit canopy, side cabin glazing, & bronze ribs
    │   ├── Fan.js                # Ducted lift-fan assembly with curved blades & spin() API
    │   ├── Fuselage.js           # Lofted teardrop composite hull, dorsal spine, & vents
    │   ├── Interior.js           # Cabin floor, 4-seat layout, dashboard, & avionics MFDs
    │   ├── LandingGear.js        # Retractable nose strut/fairing & main trailing-arm pods
    │   ├── NosePropeller.js      # Scimitar 3-blade tractor propeller & spinner
    │   ├── Tail.js               # Swept T-tail vertical fin, horizontal stabilizer, & pusher pod
    │   ├── Wing.js               # Cambered NACA wings with circular cutouts & winglets
    │   └── WingtipDetails.js     # Conformal composite stripes & port/starboard/tail nav meshes
    ├── materials/
    │   ├── FanMaterial.js        # Venturi blue, shroud grey, metallic blade, & hub materials
    │   ├── GlassMaterial.js      # Clearcoat tinted optical glass with software-GL fallback
    │   ├── MaterialLibrary.js    # Centralized material registry & quality-preset sync
    │   ├── MetalMaterial.js      # Brushed aluminum struts, bronze trim, & tire rubber
    │   └── PaintMaterial.js      # Clearcoat pearl-white paint & dark composite stripes
    ├── textures/
    │   ├── NormalMaps.js         # Procedural 512px mipmapped ocean wave normal map
    │   ├── ProceduralTextures.js # Canvas-generated panel lines, carbon weave, & roughness maps
    │   └── TextureFactory.js     # Texture loader with zero-404 procedural fallback
    ├── lights/
    │   ├── LightRig.js           # Sun, hemisphere, fill, & rim lighting rig
    │   ├── NavLights.js          # Synchronized nav-light emissive & PointLight strobe logic
    │   ├── SunLight.js           # Directional sun light & shadow frustum configuration
    │   └── TimeOfDay.js          # Pure 24-hour solar elevation & color temperature curve
    ├── environment/
    │   ├── Clouds.js             # Scrolling soft-sprite volumetric cloud layer
    │   ├── EnvMap.js             # Procedural RoomEnvironment PMREM reflection generator
    │   ├── EnvironmentManager.js # Seamless environment switching & scroll-speed dispatch
    │   ├── Ocean.js              # Animated undulating deep-blue ocean mesh
    │   ├── Sky.js                # Shader-driven atmospheric gradient sky dome
    │   ├── Studio.js             # Architectural studio floor disc & concentric apron markings
    │   └── Terrain.js            # Procedural canyon heightmap & winding river plane
    ├── motion/
    │   ├── CruiseMotion.js       # Cruise banking angle & forward background speed driver
    │   ├── FanController.js      # Per-fan RPM targets, counter-rotation, & inertial spooling
    │   ├── FlightController.js   # Flight-mode state machine (Hover | Transition | Cruise)
    │   ├── Formation.js          # 3 distant escort formation aircraft clones
    │   ├── GearAnimation.js      # Smooth gear retraction & extension kinematics
    │   ├── HoverMotion.js        # Gentle vertical bobbing & micro-attitude stabilization
    │   └── TransitionBlend.js    # Smoothstep aerodynamic blend factor between flight regimes
    ├── wireframe/
    │   ├── EdgesOverlay.js       # Toggleable EdgesGeometry line overlay
    │   ├── WireframeMode.js      # Non-destructive wireframe toggle restoring original states
    │   └── XRayMode.js           # Translucent cyan X-Ray material swap + edge outlines
    ├── viewer/
    │   ├── CameraPresets.js      # Smoothly damped camera preset transitions
    │   ├── Controls.js           # OrbitControls with polar limits, damping, & auto-rotate
    │   ├── Hotkeys.js            # Keyboard shortcuts for views, modes, & toggles
    │   └── Picking.js            # Raycaster part selection, emissive highlight, & badge event
    ├── render/
    │   ├── HighResRender.js      # 4K offscreen render capture (opaque or alpha-transparent)
    │   ├── PostProcessing.js     # EffectComposer pipeline (RenderPass, Bloom, FXAA, OutputPass)
    │   ├── QualityPresets.js     # Dynamic pixelRatio, shadow resolution, & post-FX scaling
    │   ├── Screenshot.js         # Instant PNG viewport capture
    │   └── Shadows.js            # Runtime shadow-casting toggle
    ├── ui/
    │   ├── Labels.js             # Complete EN / AR localization dictionary & part metadata
    │   ├── Panel.js              # Grouped lil-gui builder, HUD bindings, & RTL switcher
    │   └── styles.css            # Viewport layout, dark HUD cards, & RTL gui alignment
    └── utils/
        ├── dispose.js            # Recursive BufferGeometry & Material disposal helper
        ├── geometry.js           # NACA 4-digit airfoil sampler, lofted hulls, & curved blades
        └── math.js               # Clamp, lerp, mapRange, smoothstep, & cubic easing helpers
```

---

## Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `1` – `6` | Switch camera preset (`3/4 Hero`, `Top-Down`, `Side`, `Front`, `Underside`, `Cockpit`) |
| `M` | Cycle flight mode (`Hover` → `Transition` → `Cruise`) |
| `W` | Toggle `Wireframe` display mode |
| `X` | Toggle `X-Ray` display mode |
| `E` | Toggle `Edges` display mode |
| `G` | Extend / retract landing gear |
| `L` | Toggle navigation light blinking |
| `H` | Show / hide the control panel |
| `Space` | Toggle camera auto-rotate |

*Tip: Left-drag to orbit, right-drag to pan, scroll to zoom, and left-click any part of the eVTOL to inspect its engineering name and details.*

---

## Tech Stack

- **3D Engine**: [Three.js](https://threejs.org/) (`three` `^0.187.0`)
- **Control UI**: [lil-gui](https://lil-gui.georgealways.com/) (`lil-gui` `^0.21.0`)
- **Build Tooling**: [Vite](https://vitejs.dev/) (`vite` `^8.3.0`)
- **Testing & Type Checking**: Node built-in test runner via `tsx` (`tests/logic.test.js`) & TypeScript `tsc --noEmit`

---

## Getting Started

### Prerequisites
- **Node.js** `v20+`
- **npm** `v10+`

### Installation & Local Development
```bash
npm install && npm run dev
```
The development server launches at `http://localhost:3000`.

### Available Scripts
| Command | Description |
| :--- | :--- |
| `npm run dev` | Start Vite development server on port `3000` |
| `npm run build` | Build optimized production bundle into `dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run static type/syntax check (`tsc --noEmit`) |
| `npx tsx --test tests/logic.test.js` | Execute pure-logic unit tests (math, airfoils, EventBus, lighting, flight blending) |

---

## Optional External Textures

By default (`SETTINGS.loadExternalTextures = false` in `src/config/settings.js`), all surface normal and roughness maps are generated procedurally in memory so there are zero missing asset requests. To supply custom maps, place texture files inside `public/textures/` and enable `loadExternalTextures: true`.

---

## Author & Ownership

**Owner & Developer:** **Eng. Yousef Hosny Saad**
