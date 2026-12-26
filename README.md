# Santa Singh: Desi Flying Tuktuk

A small procedural 3D browser adventure built with HTML, CSS, JavaScript and Three.js. No build step or backend is required. The town, shops, characters and vehicle are generated from 3D meshes. Eight gift missions, a tutorial, walk/drive/flight modes, obstacles, a minimap, touch controls, subtitle settings and local progress are included.

## Publish on GitHub Pages
1. Extract the ZIP. Upload **the contents** of the Santa-Singh folder to the root of your repository (index.html must be at the root, alongside style.css and js/).
2. Open repository Settings > Pages. Under Build and deployment choose Deploy from a branch, select main and / (root), then Save.
3. Open the published URL when deployment completes. Use HTTPS. Keep all filenames and capitalization unchanged.

## Dependency
Three.js 0.160.1 is imported from jsDelivr at runtime in js/main.js. An internet connection is required to load the engine. For offline hosting, download `three.module.js` from the same version of the Three.js npm package, place it in `lib/`, and replace the CDN import with `./../lib/three.module.js`. Include the Three.js MIT license when distributing it. All game art is generated locally; there are no external art or audio files.

## Controls
- Walk: WASD or arrows; Shift to run; E to interact.
- Enter or exit auto: E when near it. W/S accelerate/reverse; A/D steer.
- F toggles flight and landing. Space rises; C descends. B boosts; H rings the bell.
- Drag the view to rotate the camera. Escape pauses.
- On touch devices use the left joystick and right action buttons; drag the view to look around.
- Start with the tutorial. Meet Bunty, accept the request, visit the food shop, approach the keeper and select the gift, then return to Bunty. Select later missions from the mission selection panel. Free roam remains available after deliveries.

## Settings and saving
Settings include Hindi, Roman Hindi and English subtitles, browser speech synthesis, sound volume, graphics pixel ratio and camera sensitivity. Browser voices depend on installed system voices. Progress and settings are saved in localStorage on the current browser and origin. Starting a new game can reset progress. Browser storage may be disabled in private modes.

## Files
- `index.html`: game shell and HUD
- `style.css`: responsive interface and touch controls
- `js/main.js`: input, movement, camera, UI, missions, sound, save and rendering
- `js/world.js`: procedural town, shops, characters and vehicle
- `js/kit.js`: shared mesh and material helpers
- `js/data.js`: mission and town data

## Notes
The game requires WebGL and a modern browser. Use landscape on a phone for more room. The low preset reduces pixel ratio. Audio begins after user interaction and depends on browser permissions. This is a compact procedural interpretation: it uses synthesized chimes and simple mesh characters, rather than a fully rigged console-quality asset pack. Test on your target device after publishing.
