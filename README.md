# Mars-wars-xbox
Video game public playable

## Mars Wars 3026 Field Ops (browser build)

A lightweight, installable browser game based on the 12 Mars mission HUD panels. It runs as a static site and supports touch controls, keyboard, and standard browser gamepads. The mobile layout is designed for phone screens; Xbox players can open the hosted page in Microsoft Edge and use a connected controller.

### Run locally

From the repository root, serve the `web` directory over HTTP (service workers require localhost or HTTPS):

```sh
python -m http.server 8000 --directory web
```

Open `http://localhost:8000` in a browser. For mobile/cloud play, publish the `web/` directory as a static site over HTTPS. On Xbox, open that HTTPS URL in Edge. The game is a browser experience, not a native Xbox package, and cloud streaming availability depends on the hosting/browser setup.

### Controls

- Move: WASD, arrow keys, left stick, or the on-screen joystick
- Fire: Space, controller A/RT, or the FIRE touch button
- Dash: Shift, controller B, or the DASH touch button
- Pause: Escape/P or the PAUSE button
- Mission select: MISSIONS button
