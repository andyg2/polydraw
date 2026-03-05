# PolyDraw

A browser-based polygon drawing and editing tool built on the HTML5 Canvas API. Draw polygons over a background image, then reshape, move, and manage them interactively. Polygon coordinates are stored in original image pixel space, so they remain correctly positioned when the viewport is resized.

## Getting Started

1. Place your background image in the project directory and update the filename in `index.html` (line 79):
   ```js
   bgImage.src = 'your-image.jpg';
   ```
2. Serve the project via a web server (e.g. XAMPP, Live Server) and open `index.html` in a browser.
   - If no image is found, a subtle dot grid is shown as a fallback.

## Controls

### Drawing Polygons

| Action | Description |
|---|---|
| **Left click** (on empty space) | Place a marker node. Subsequent clicks add more nodes connected by lines. |
| **Left click** (on first node) | Close the polygon. Requires at least 3 nodes. The first node is highlighted green to indicate it is the close target. |
| **Escape** | Cancel the polygon currently being drawn. |

### Editing Completed Polygons

| Action | Description |
|---|---|
| **Drag a marker** | Move an individual node to reshape the polygon. |
| **Drag inside a polygon** | Move the entire polygon (all nodes move together). |
| **Left click on an edge** | Insert a new node at that point on the edge. The node immediately enters drag mode for precise placement. |
| **Ctrl + click a marker** | Delete the marker. A polygon must retain at least 3 nodes, so deletion is ignored if the polygon has only 3. |
| **Right click inside a polygon** | Open the context menu. |

### Context Menu

Right-clicking a completed polygon opens a menu with the following actions:

| Action | Description |
|---|---|
| **Delete Polygon** | Remove the polygon entirely. |
| **Change Fill Color** | Set a new fill color (supports any CSS color value, e.g. `#ff0000`, `rgba(255,0,0,0.3)`). |
| **Change Stroke Color** | Set a new stroke/outline color. |
| **Duplicate Polygon** | Create a copy offset by 30px in image space. |
| **Bring to Front** | Move the polygon to the top of the draw order. |
| **Send to Back** | Move the polygon to the bottom of the draw order. |

## Image Coordinate System

All polygon node coordinates are stored as **original image pixel coordinates**, not canvas/screen coordinates. This is the core design principle:

- **Background image display** -- The image is rendered using a "contain" fit: scaled to be fully visible without cropping, centered within the viewport, with dark letterboxing on any remaining space.
- **Coordinate storage** -- When a node is placed or dragged, the canvas pixel position is converted to the corresponding pixel on the original image. For example, on a 4000x3000 image displayed in a 1200x900 viewport, a click at the center of the canvas stores `{x: 2000, y: 1500}`.
- **Viewport independence** -- On window resize, the image rect is recalculated and all polygon points are converted back from image space to the new canvas positions. Polygons stay pinned to the same features in the image regardless of viewport size.

### Coordinate Conversion Functions

| Function | Description |
|---|---|
| `canvasToImageCoords(cx, cy)` | Converts a canvas pixel position to image pixel coordinates. |
| `imageToCanvasCoords(ix, iy)` | Converts image pixel coordinates to the current canvas position. |
| `getCanvasPoints(points)` | Converts an array of image-space points to canvas-space for rendering/hit detection. |
| `calcImageRect()` | Returns the current image display rect: `{ x, y, w, h, scale }`. |

## Change Callback

The `onPolygonChange(polyIdx)` function is called whenever any polygon's nodes are modified (creation, drag, node insertion, node deletion). It logs all polygons with their image-pixel coordinates, flagging which polygon triggered the event:

```js
// Console output example:
Polygon change — active: 1 all: [
  { index: 0, active: false, points: [{x: 100, y: 200}, {x: 300, y: 200}, {x: 200, y: 400}] },
  { index: 1, active: true,  points: [{x: 500, y: 100}, {x: 700, y: 100}, {x: 700, y: 300}, {x: 500, y: 300}] }
]
```

Replace the `console.log` in `onPolygonChange` with your own logic (e.g. POST to a server, update a UI panel) to consume the data.

## Customizing the Context Menu

The context menu is driven by the `menuActions` array in the script. Each entry is an object with a `label` and an `action` function that receives the polygon index:

```js
const menuActions = [
  {
    label: 'My Custom Action',
    action: (polyIdx) => {
      // Access the polygon: polygons[polyIdx]
      // Points are in image pixel coordinates
      // Modify it, then call draw() to re-render
    }
  },
  // Add 'separator' as a string entry to insert a visual divider
];
```

## Configuration

Key constants at the top of the script:

| Constant | Default | Description |
|---|---|---|
| `MARKER_RADIUS` | `7` | Radius of node markers in screen pixels. |
| `CLOSE_THRESHOLD` | `12` | Distance in screen pixels from the first node to trigger polygon closure. |
| `MIN_MARKERS` | `3` | Minimum number of nodes a polygon must retain (prevents deletion below this). |
| `EDGE_THRESHOLD` | `8` | Distance in screen pixels from an edge to trigger node insertion on click. |

Note: `MARKER_RADIUS`, `CLOSE_THRESHOLD`, and `EDGE_THRESHOLD` operate in screen/canvas pixels so they feel consistent regardless of image size or zoom level.

## Polygon Data Structure

Each completed polygon is stored in the `polygons` array as:

```js
{
  points: [{ x, y }, ...],  // Array of node coordinates in IMAGE pixel space
  color: 'hsl(...)',         // Stroke color
  fillColor: 'hsla(...)'    // Fill color (semi-transparent)
}
```

## Architecture

The application is a single `index.html` file with no external dependencies:

- **Canvas rendering** -- All drawing (background image, polygons, markers, in-progress lines) happens in the `draw()` function, called on every state change. Polygon points are converted from image space to canvas space each frame via `getCanvasPoints()`.
- **Image fitting** -- Uses "contain" mode (`Math.min(cw/iw, ch/ih)`) to scale the image fully within the viewport. The computed rect (`imgRect`) drives all coordinate conversions.
- **Hit detection** -- Uses ray-casting (`pointInPolygon`) for polygon area detection, distance-to-segment (`distToSegment`) for edge detection, and Euclidean distance for marker detection. All hit tests convert stored image coordinates to canvas space before comparing against mouse position.
- **Context menu** -- A styled DOM `<div>` positioned at the click location, populated dynamically from the `menuActions` array.
- **Background layer** -- An `Image` object drawn first each frame using contain fit. Falls back to a dot grid if the image fails to load.

## Browser Support

Works in all modern browsers that support the HTML5 Canvas API (Chrome, Firefox, Edge, Safari).
