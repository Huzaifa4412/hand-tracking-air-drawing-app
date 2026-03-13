# Air Drawing ✨

A hand-tracking air drawing web application that lets you draw in the air using your index finger. Simply hold the Shift key and move your hand to create beautiful glowing golden strokes on a dark canvas.

![Demo](https://img.shields.io/badge/MediaPipe-Hands-orange) ![Static HTML](https://img.shields.io/badge/Type-Static%20HTML-blue)

## How to Use

### Getting Started

1. **Open the application**
   - Open `index.html` directly in your web browser, or
   - Serve it using a local HTTP server:
     ```bash
     # Python 3
     python -m http.server 8000

     # Node.js (if you have http-server installed)
     npx http-server
     ```
   - Then navigate to `http://localhost:8000`

2. **Allow camera access**
   - The app will request permission to use your webcam
   - Click "Allow" to enable hand tracking

3. **Position yourself**
   - Stand or sit in front of your camera
   - Make sure your hand is clearly visible
   - The app detects up to 1 hand at a time

### Drawing Controls

| Action | Control |
|--------|---------|
| **Draw** | Hold `Shift` key and move your index finger |
| **Clear canvas** | Press `Space` bar |
| **Hover/Position** | Release `Shift` (cursor shows as golden circle) |
| **Drawing mode** | Hold `Shift` (cursor shows as white circle) |

### Tips for Best Results

- **Lighting**: Ensure good lighting so your hand is clearly visible
- **Distance**: Position yourself about 1-2 feet from the camera
- **Movement**: Move your hand smoothly for better stroke quality
- **Background**: A plain background works best for hand detection

## How It Works

The application uses:
- **MediaPipe Hands** for real-time hand landmark detection
- Your **index finger tip** (landmark 8) as the drawing cursor
- **Exponential smoothing** to reduce jitter in hand tracking
- **Canvas API** to render glowing golden strokes

## Browser Requirements

- Modern browser with JavaScript enabled (Chrome, Firefox, Safari, Edge)
- Webcam access
- HTTPS or localhost (required for camera access)

## Keyboard Shortcuts

- `Shift` - Toggle drawing mode (hold to draw)
- `Space` - Clear all strokes

## Visual Feedback

- **Golden cursor**: Hover mode (not drawing)
- **White cursor**: Drawing mode (holding Shift)
- **Hand overlay**: Semi-transparent visualization of hand skeleton
- **Glowing strokes**: Golden neon effect with shadow blur

## License

Free to use and modify.

---

Made with MediaPipe Hands and vanilla JavaScript.
