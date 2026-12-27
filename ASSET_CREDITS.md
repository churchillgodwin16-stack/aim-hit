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

Runtime asset hosting means these models and sounds require an internet connection. A future packaging pass can bundle optimized copies locally to reduce external dependencies and improve load reliability.


## Wilderness Expedition — wildlife and woodland assets

### 3D environment

- Oak woodland glade, a mixed woodland scene with varied tree species, deadwood, rocks, ferns and moss: https://cdn.3dassets.dev/assets/3884/v1/model.glb
- Asset details and CC0 1.0 license: https://3dassets.dev/assets/temperate-forest-ecology-oak-woodland-gl-d28b8a78-starter-scene

The scene is streamed as nearby tiles around the player so the reserve continues as the player explores.

### Wildlife models

All listed models are CC0 1.0:

- Red deer stag: https://cdn.3dassets.dev/assets/30203/v1/model.glb — https://3dassets.dev/assets/exotic-wildlife-hd-red-deer-stag-82f8d92a
- Forest boar, jointed with idle/head-turn animation: https://cdn.3dassets.dev/assets/32710/v1/model.glb — https://3dassets.dev/assets/fps-survival-forest-outpost-creature-boar-2eae041a
- Timber wolf, jointed with idle/head-turn animation: https://cdn.3dassets.dev/assets/32709/v1/model.glb — https://3dassets.dev/assets/fps-survival-forest-outpost-creature-wolf-4be4d311
- Bengal tiger standing and prowling poses: https://cdn.3dassets.dev/assets/30200/v1/model.glb and https://cdn.3dassets.dev/assets/30235/v1/model.glb — https://3dassets.dev/packs/exotic-wildlife-hd
- Grizzly bear: https://cdn.3dassets.dev/assets/30206/v1/model.glb — https://3dassets.dev/assets/exotic-wildlife-hd-grizzly-bear-0638d906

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

- River Walk 2 HDRI by Greg Zaal, Poly Haven, CC0 1.0: https://polyhaven.com/a/river_walk_2
- 1K HDR runtime file: https://dl.polyhaven.org/file/ph-assets/HDRIs/hdr/1k/river_walk_2_1k.hdr

The panorama supplies a natural 360-degree forest backdrop and image-based lighting behind the streamed 3D woodland tiles.
