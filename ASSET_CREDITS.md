# AIM & HIT — Asset Credits

## 3D weapon models

The prototype loads these CC0 1.0 Universal GLB assets from 3DAssets.dev at runtime:

- Service Pistol — https://3dassets.dev/assets/mega-weapon-pack-service-pistol-f84987cb
- Side By Side Shotgun — https://3dassets.dev/assets/mega-weapon-pack-side-by-side-shotgun-ff9aedbf
- Folding Stock Rifle (AK-style stamped receiver profile) — https://3dassets.dev/assets/mega-weapon-pack-folding-stock-rifle-0d758f97
- Chassis Bolt Sniper — https://3dassets.dev/assets/mega-weapon-pack-bolt-sniper-chassis-fd49ba43
- Integrally Suppressed Rifle — https://3dassets.dev/assets/mega-weapon-pack-suppressed-rifle-a982b251

Each source page identifies its model as CC0 1.0. The in-game models are resized and positioned for the first-person camera. They are generic game assets and are not claims about any specific manufacturer's real-world product.

## Recorded firing audio

The game uses recorded audio files from the public repository https://github.com/yegors/hard-lines. Its `public/audio/README.md` documents the firearm samples as CC0 1.0 recordings from The Free Firearm Sound Library, including pistol, shotgun, rifle and sniper categories. The app currently loads the small WAV files directly from the repository's raw-content host.

- Source audio repository: https://github.com/yegors/hard-lines
- Sound library: https://opengameart.org/content/the-free-firearm-sound-library
- License: CC0 1.0

Wildlife models, the forest HDRI and the PBR forest-floor textures are bundled into the GitHub Pages build. The streamed woodland tile, dressing props and ambient/audio files still load from their external source URLs and require an internet connection.


## Wilderness Expedition — wildlife and woodland assets

### 3D environment

- Oak woodland glade, a mixed woodland scene with varied tree species, deadwood, rocks, ferns and moss: https://cdn.3dassets.dev/assets/3884/v1/model.glb
- Asset details and CC0 1.0 license: https://3dassets.dev/assets/temperate-forest-ecology-oak-woodland-gl-d28b8a78-starter-scene

The scene is streamed as nearby tiles around the player so the reserve continues as the player explores.

### Wildlife models

The previous static wildlife models have been replaced with rigged, animated GLB models. The GitHub Pages build downloads these files and bundles them under `assets/wildlife/`, so gameplay loads them from the same origin as the game instead of depending on third-party cross-origin requests.

All five models are by vinish.dev and are released under Creative Commons Attribution 4.0 (CC BY 4.0), which permits commercial use with attribution:

- `assets/wildlife/deer.glb` — Red deer stag, Idle, Walk and Run.
  Source: https://vinish.dev/free-3d-models/deer-elk-and-moose
- `assets/wildlife/boar.glb` — Wild boar, 14 moves including Walk, Run, Attack, Hit and Death.
  Source: https://vinish.dev/free-3d-models/premium-wild-animals
- `assets/wildlife/wolf.glb` — Gray wolf, Idle, Walk, Trot, Run, Sit and Bark.
  Source: https://vinish.dev/free-3d-models/wolves-and-foxes
- `assets/wildlife/tiger.glb` — Tiger, Idle, Walk, Trot, Run, Sit and Roar.
  Source: https://vinish.dev/free-3d-models/big-cats
- `assets/wildlife/bear.glb` — Grizzly bear, Idle, Walk, Trot, Run, Sit and Roar.
  Source: https://vinish.dev/free-3d-models/bears

Required in-game attribution: "Wildlife models by vinish.dev (https://vinish.dev/free-3d-models/), CC BY 4.0." A visible credit is shown on the Wilderness Expedition intro screen.

### Wildlife audio

- Red deer calls: British Library recording hosted by Wikimedia Commons, reuse permission verified through Wikimedia VRT.
- Boar growls: “Boar.Grwls(1).ogg” by GrWolf1129, CC BY-SA 4.0 — https://commons.wikimedia.org/wiki/File:Boar.Grwls(1).ogg
- Wolf howls: U.S. Fish & Wildlife Service recording, public domain — https://commons.wikimedia.org/wiki/File:Wolf_howls.ogg
- Bear growl: “Bear growl.ogg” by Shizhao, CC BY 3.0 — https://commons.wikimedia.org/wiki/File:Bear_growl.ogg
- Tiger roar: “Full Short Tiger Roar 06”, SFXMint, CC0 1.0 — https://sfxmint.com/sounds/short-tiger-roar-06
- Forest birdsong: BlackBirdsHelloHelloHowAreYou.mp3, CC0 collection — https://github.com/baziez/free-effects

Animal calls are triggered at intervals when wildlife is within hearing range; the forest birdsong is a quiet ambient layer. The tiger clip is a generated game sound effect, not a field recording.


### Forest ground dressing

Additional CC0 1.0 environment props from the FPS Survival Forest Outpost pack are placed around streamed woodland tiles:

- Fallen log: https://cdn.3dassets.dev/assets/32687/v1/model.glb
- Boulder cluster: https://cdn.3dassets.dev/assets/32688/v1/model.glb
- Forest undergrowth: https://cdn.3dassets.dev/assets/32689/v1/model.glb
- Fern cluster: https://cdn.3dassets.dev/assets/32690/v1/model.glb
- Pack page: https://3dassets.dev/assets/fps-survival-forest-outpost


### 360-degree forest panorama and lighting

- Niederwihl Forest HDRI, Poly Haven, CC0 1.0: https://polyhaven.com/a/niederwihl_forest
- Bundled runtime file: `assets/environment/niederwihl_forest_1k.hdr`

The sharper forest panorama supplies a continuous natural woodland backdrop and image-based lighting behind the streamed 3D tiles.

### Forest-floor PBR textures

- Forrest Ground 01, Poly Haven, CC0 1.0: https://polyhaven.com/a/forrest_ground_01
- Diffuse: `assets/environment/forrest_ground_01_diff_1k.jpg`
- OpenGL normal: `assets/environment/forrest_ground_01_nor_gl_1k.jpg`
- Roughness: `assets/environment/forrest_ground_01_rough_1k.jpg`

These locally bundled maps replace the plain green ground material with natural leaf litter, soil detail and surface relief.
