# VANGUARD 100

A 100-level 3D first-person shooter that runs in the browser from a single HTML file, built with Three.js loaded from a CDN.

Play it: https://subaruflugle.github.io/vanguard-100/

## What is in it

- Start screen with Play, Levels (100), Shop, How to play and a sound toggle
- 100 levels generated from a progression config, with lock state, best score and a 3-star rating per level saved in `localStorage`
- Shop: 5 weapons (pistol, SMG, shotgun, assault rifle, rocket launcher) and 4 characters (recruit, scout, tank, sniper), bought with coins earned in levels
- Three enemy classes with their own models and behaviour: grunt, runner (fast, closes in) and heavy (slower, more health, keeps distance); each is a low-poly humanoid with a walk cycle, a visor and a death animation
- Each weapon has its own 3D viewmodel, its own gunshot, and its own impact effect
- Gameplay: pointer-lock mouse look, WASD, sprint, jump, reload, hitscan and projectile weapons, enemies that chase, keep distance and shoot back, pickups, HUD, pause, level complete and game over
- Mobile touch controls: joystick, fire button, drag to look
- Procedural WebAudio sound engine and looping music, generated in code, no audio files
- Weapon and character art in `assets/`, generated with Gemini

## Credits

- Game code: Gemini, then a second pass with ChatGPT
- Weapon and character art: Gemini image generation
- Sound engine and music: written by Gemini as WebAudio synthesis code

## Controls

WASD move, mouse look, left click fire, R reload, Shift sprint, Space jump, Esc pause.
