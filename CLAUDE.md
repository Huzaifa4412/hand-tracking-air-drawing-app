# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ramadan Air Pen is a single-file web application for hand-tracking air drawing. Users can draw in the air using their index finger, with the application capturing hand movements via webcam and rendering them as glowing golden strokes on a dark canvas.

## Running the Application

This is a static HTML application with no build process:

- **Run locally**: Open `index.html` directly in a modern web browser, or serve it via any local HTTP server (e.g., `python -m http.server` or VS Code Live Server)
- **Camera access required**: The application requires webcam permission for hand tracking

## Architecture

The entire application lives in `index.html` with three main sections:

### Dependencies (loaded via CDN)
- `@mediapipe/camera_utils` - Camera capture
- `@mediapipe/drawing_utils` - Hand landmark visualization helpers
- `@mediapipe/hands` - Hand detection and landmark tracking

### Core Application Flow
1. **Camera Setup**: `Camera` from MediaPipe captures frames at 1280x720
2. **Hand Detection**: `Hands` processes each frame, detecting up to 1 hand
3. **Render Loop**: The `run()` callback executes on every frame:
   - Draws video feed as background
   - Applies dark overlay for aesthetic
   - Renders all saved strokes from `strokes` array
   - Tracks index finger tip (landmark 8)
   - Smooths coordinates using exponential smoothing factor of 0.45
   - Draws cursor indicator (white when drawing, golden when hovering)

### Controls
- **Hold Shift**: Draw (add points to current stroke)
- **Press Space**: Clear all strokes
- **Canvas is mirrored**: `transform: scaleX(-1)` creates mirror effect for natural interaction

### Data Structures
- `strokes`: Array of stroke arrays, each containing `{x, y}` coordinate objects
- `currentStroke`: Reference to the currently active stroke (pushed to `strokes` when drawing begins)

## Styling

The drawing uses a Ramadan-themed golden aesthetic:
- Stroke color: `#F5D061` (golden)
- Shadow/glow effect: `shadowBlur: 15` for neon-like appearance
- Background: Dark overlay `rgba(10,6,2,0.35)` over video feed
