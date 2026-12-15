# Traffic Racer 3D

A responsive endless traffic racer built with Three.js and Vite. It runs in modern desktop and mobile browsers and can be wrapped for Android with Capacitor.

## Requirements
- Node.js 20+
- npm

## Run
```bash
npm install
npm run dev
```

## Production build
```bash
npm run build
npm run preview
```

## Controls
- Steer: A/D or ←/→; touch left/right buttons
- Accelerate: W or ↑; hold GAS
- Brake: S or ↓; hold BRAKE
- Nitro: Space/Shift; hold N₂O
- Pause: P/Escape or pause button
- Start: Enter or START RACE

## Android
Install Android Studio, Android SDK and JDK 17+, then:
```bash
npm install
npm run android:add   # first time only
npm run android:sync
npm run android:open
```
In Android Studio run the app on a device/emulator. The web build is at `dist/`.
