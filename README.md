# Neon Physics Playground

A ridiculously interactive neon particle playground built with pure HTML/CSS/vanilla JavaScript - zero libraries.

## Features

- 🎨 Three interaction modes: Paint, Fireworks, and Orbit
- ✨ Physics simulation with gravity wells
- 🎵 Audio feedback
- 📱 Mobile-friendly with touch support
- 🎮 Keyboard shortcuts
- 💾 Settings persistence

## Deployment

This is a static HTML application that can be deployed to Vercel:

```bash
vercel deploy
```

## Local Development

Simply open `index.html` in a modern web browser, or use a local server:

```bash
python -m http.server 8000
# or
npx serve
```

Then visit `http://localhost:8000`

## Controls

- **Drag**: Paint particles
- **Tap/Click**: Create fireworks burst
- **Hold**: Spawn gravity well
- **Keyboard Shortcuts**:
  - `1` - Paint mode
  - `2` - Fireworks mode
  - `3` - Orbit mode
  - `Space` - Pause/Resume
  - `C` - Clear canvas
  - `Mouse Wheel` - Adjust brush size
