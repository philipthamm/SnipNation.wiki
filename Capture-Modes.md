Press **Print Screen** or choose **New Screenshot** in the gallery. The overlay displays a frozen view of the desktop. Dashed guides follow the pointer to the edges of its monitor, and a green outline previews the current snap target or drag selection. The guides and outline stay in the overlay.

## Capture a region

1. Move to one corner of the area you want.
2. Hold the left mouse button and drag diagonally to the other corner.
3. Release to capture the region. You can drag across monitors if the area spans them.

![Active region capture showing a green rectangle and full monitor guides](https://raw.githubusercontent.com/wiki/philipthamm/SnipNation/images/capture-region.png)

## Capture a window or an individual control

1. Hover over the application window. Pause briefly over a specific pane, button, or control for a smaller outline where the application exposes one.
2. Check the green outline before clicking. Hold **Shift** to use whole-window snapping while the key is held.
3. Click the highlighted area, or press **Enter** to confirm the highlight.

If a window has an overlapping pop-up, hover over the pop-up to capture just its bounds. To capture the visible app and the pop-up together, hold **Shift** and point at an exposed part of the parent window. Windows are captured as they appear on the desktop, with any overlapping content inside the frame.

![Window snapping with a green outline around the whole sample document](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/capture.png)

*The same green outline can mark a small control or an entire window. Use it to check exactly what will be included.*

## Capture a monitor or the full desktop

| Action | Result |
| --- | --- |
| Single-click an unmarked area | Captures the monitor containing the pointer. |
| Quickly double-click | Captures the entire desktop across all monitors. |
| Press **Esc** or right-click | Cancels the capture, including during a drag or while the overlay is waiting to distinguish a single click from a double-click. |

A single click has a brief delay so SnipNation can recognize a double-click. If a target is highlighted, a single click captures the target. An area with no outline captures the monitor. On monitors placed diagonally or staggered, gaps between displays can appear as black areas in a capture spanning both.

The captured image is saved and copied to the clipboard. Open the [gallery](https://github.com/philipthamm/SnipNation/wiki/Gallery) to revisit it or press **Ctrl+V** in the destination app.
