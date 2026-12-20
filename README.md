# FlashRemake

FlashRemake is a browser-based remaster of Ultimate Flash Face. It allows users to construct, customize, and export facial composites directly in their browser.

## Features

- **Component Library:** Browse facial components through category tabs and a scrollable thumbnail grid.
- **Face Composition:** Add and replace facial features directly on the canvas.
- **Canvas Renderer:** Low-resolution native rendering with pixelated scaling.
- **Grayscale Processing:** Adjustable contrast and brightness with grayscale filtering.
- **Layer Management:** Select, move, reorder, and delete individual components.
- **Transform Controls:** Adjust position, width, height, rotation, opacity, and flipping.
- **Keyboard Controls:** Use arrow keys to move selected components.
- **PNG Export:** Export crisp pixelated or smooth anti-aliased images.
- **JSON Support:** Save and load face compositions.
- **Dark Mode:** Switch between light and dark interface themes.

## Use FlashRemake

FlashRemake is available directly through GitHub Pages. No installation or local server is required.

**Website:** [Insert GitHub Pages URL]

Alternatively, download the HTML application and run it locally in a compatible browser.

## Download

Download `FlashRemake.html` from the repository's Releases section or directly from the repository.

When downloading the application, keep the required asset folders alongside the HTML file so the component library can load correctly.

## Controls

| Action | Control |
|---|---|
| Add or replace a component | Click a thumbnail |
| Select a component | Click the component |
| Move a component | Drag it |
| Nudge a component | Arrow keys |
| Delete a component | Delete selected layer |
| Transform a component | Transform controls |
| Change layer order | Layer controls |
| Save a composition | Save Face JSON |
| Load a composition | Load Face JSON |
| Export an image | Select an export mode |
| Reset the composition | Clear All |

## Export Modes

**Crisp Export**

Upscales the native canvas without smoothing to preserve its pixelated appearance.

**Smooth Export**

Renders the composition at a higher resolution with image smoothing enabled.

Both export modes retain the grayscale and contrast processing.

## Technology

- HTML5
- CSS
- JavaScript
- HTML Canvas API

FlashRemake is designed to run in modern web browsers without requiring additional software or dependencies.