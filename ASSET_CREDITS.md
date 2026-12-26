# AIM & HIT — Asset Credits

## 3D weapon models

The prototype loads these CC0 1.0 Universal GLB assets from 3DAssets.dev at runtime:

- Target Pistol — https://3dassets.dev/assets/mega-weapon-pack-target-pistol-67cfb6b8
- Semi-Automatic Shotgun — https://3dassets.dev/assets/tactical-shooter-hill-town-semi-auto-shotgun-eed4a083
- Attacker Assault Rifle — https://3dassets.dev/assets/tactical-shooter-hill-town-attacker-assault-rifle-b84190ac
- Chassis Bolt Sniper — https://3dassets.dev/assets/mega-weapon-pack-bolt-sniper-chassis-fd49ba43
- Battle Rifle — https://3dassets.dev/assets/fps-weapon-set-and-firing-range-battle-rifle-5ba2a611

Each source page identifies its model as CC0 1.0. The in-game models are resized and positioned for the first-person camera. They are generic game assets and are not claims about any specific manufacturer's real-world product.

## Recorded firing audio

The game uses recorded audio files from the public repository https://github.com/yegors/hard-lines. Its `public/audio/README.md` documents the firearm samples as CC0 1.0 recordings from The Free Firearm Sound Library, including pistol, shotgun, rifle and sniper categories. The app currently loads the small WAV files directly from the repository's raw-content host.

- Source audio repository: https://github.com/yegors/hard-lines
- Sound library: https://opengameart.org/content/the-free-firearm-sound-library
- License: CC0 1.0

Runtime asset hosting means these models and sounds require an internet connection. A future packaging pass can bundle optimized copies locally to reduce external dependencies and improve load reliability.
