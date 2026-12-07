# Pixel Football

A personal, offline-first 2D top-down 3v3 football game built with Phaser 3, TypeScript and Vite. Capacitor is configured for Android; the same web build is installable as an iOS PWA.

## Run
```bash
npm install
npm run dev
```

Controls: WASD / arrows to move, J to pass, Space to shoot, Tab or T to switch players. Touch devices use the virtual joystick and action buttons.

## Build
```bash
npm run build
```

## Android
```bash
npx cap add android
npm run cap:sync
npx cap open android
```

## iOS PWA
Deploy the Vite `dist` folder to Vercel. Open the deployed site in Safari and choose Share > Add to Home Screen.

v0.1 includes the playable match foundation: 3v3 teams, generated pixel-style player sprites, pitch, keyboard/touch movement, player switching, passing, shooting, basic AI, scoring and match timer. The AI and game balance need playtesting and iteration.
