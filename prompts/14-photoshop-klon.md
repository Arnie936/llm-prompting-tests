# Photoshop Klon

````text
Build a fully functional, standalone image editor inspired by Photoshop.

The final output must be a single self-contained HTML file that runs locally in the browser without any backend.

Do not use Adobe branding, logos, names, or copyrighted UI assets. Call the app:

"PixelForge Studio"

## Final Deliverable

Create one file:

index.html

The file must include:
- HTML
- CSS
- JavaScript
- All app logic
- No backend
- No build step
- No required external API keys
- No server required

The user should be able to open the file directly in a browser and use the app.

## Core Outcome

The app must feel like a real image editor, not a static demo.

It should support:

1. Canvas-based editing
2. Image import
3. Layers
4. Drawing tools
5. Selection tools
6. Text tool
7. Shape tools
8. Basic filters
9. Undo/redo
10. Export as PNG/JPEG
11. A professional dark UI similar to modern creative tools

## UI Requirements

Create a polished dark interface with:

- Top menu bar
- Left vertical toolbar
- Central canvas workspace
- Right sidebar for:
  - Layers
  - Properties
  - Filters
- Bottom status bar
- Floating canvas area with checkerboard transparency background
- Zoom controls
- Tool-specific settings panel

The UI should look premium, clean, and professional.

Use CSS only. No images required for UI icons unless created with CSS/Unicode/SVG inline.

## Layout

The app layout should contain:

### Top Bar

Include menu buttons:

- File
- Edit
- Image
- Layer
- Select
- Filter
- View
- Help

Under File, support:
- New Project
- Open Image
- Export PNG
- Export JPEG
- Clear Project

### Left Toolbar

Include tools:

- Move Tool
- Brush Tool
- Eraser Tool
- Rectangle Select Tool
- Lasso Select Tool
- Crop Tool
- Text Tool
- Rectangle Shape Tool
- Circle Shape Tool
- Line Tool
- Eyedropper Tool
- Fill Bucket Tool
- Zoom Tool
- Hand/Pan Tool

Each tool should be clickable and visually show active state.

### Center Workspace

The center area must contain:

- Main canvas
- Transparent checkerboard background
- Zoomable workspace
- Pan support
- Canvas boundary shadow
- Rulers optional but nice

### Right Sidebar

Create panels:

#### Layers Panel

Each layer should show:
- Layer name
- Visibility toggle
- Active layer highlight
- Opacity slider
- Blend mode dropdown
- Delete layer button
- Duplicate layer button
- Move layer up/down buttons

Layer support must include:
- Add new layer
- Delete layer
- Rename layer
- Reorder layers
- Hide/show layers
- Change opacity
- Merge visible layers

#### Properties Panel

Show current tool settings.

Brush:
- Size
- Color
- Opacity
- Hardness

Eraser:
- Size
- Opacity

Text:
- Font size
- Font family
- Color
- Bold/italic toggle

Shapes:
- Fill color
- Stroke color
- Stroke width

#### Filters Panel

Add buttons for:

- Grayscale
- Invert
- Sepia
- Brightness
- Contrast
- Blur
- Sharpen
- Pixelate
- Noise
- Vignette

Filters should apply to the active layer only.

## Functional Requirements

### 1. New Project

User can create a new blank project.

Default:
- Width: 1280
- Height: 720
- Transparent background

Allow custom size through a modal.

### 2. Image Import

User can upload an image from local disk.

The image should:
- Be placed on a new layer
- Fit inside the canvas while preserving aspect ratio
- Be editable afterwards

### 3. Layers

Implement real layer compositing.

Each layer should internally be its own canvas or image buffer.

The final visible image should be composed onto the main display canvas.

Required layer properties:

```js
{
  id: string,
  name: string,
  canvas: HTMLCanvasElement,
  ctx: CanvasRenderingContext2D,
  visible: boolean,
  opacity: number,
  blendMode: string,
  x: number,
  y: number,
  locked: boolean
}
```
````
