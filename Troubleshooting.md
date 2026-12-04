## Print Screen opens a different tool or does nothing

1. Check that SnipNation is running. Look in the tray, including **Show hidden icons**.
2. Try **New Screenshot** in the gallery. If it works, the issue is with the keyboard shortcut.
3. Open **Settings** and click **Register Print Screen again**. Read the status in the dialog.
4. If the key is still unavailable, right-click the tray icon and choose **Keyboard shortcuts → Ctrl+Shift+Print Screen**. The checked entry in that menu shows the current assignment.

![Settings dialog with the Register Print Screen again button](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/settings.png)

## Capture picks a different area than I expected

- Wait for a green outline before clicking. A single click without an outline captures the current monitor.
- Hold **Shift** if it keeps snapping to a small control. Hover over the exposed part of a parent window to capture it with an overlapping pop-up.
- For a control that does not snap, draw the area yourself and release.
- See [Capture modes](https://github.com/philipthamm/SnipNation/wiki/Capture-Modes) for examples of windows, monitors, regions, and cancellation.

![Capture mode showing the green window frame and the dashed guides](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/capture.png)

## The gallery is empty or screenshots are missing

Open **Settings** and verify **Screenshot folder**. The gallery shows recent thumbnails from the selected folder. Use **Open folder in File Explorer** to see everything there. If you recently changed the path, check the old folder. If a folder is unavailable or read-only, pick a writable location and take a new test screenshot.

## I pasted the wrong image or the clipboard was busy

Use **Ctrl+Shift+C** in the editor for the full screenshot, or right-click a gallery thumbnail and choose **Copy**. In the editor, **Ctrl+C** copies the selected element for use as an editable object. If a copy reports that the clipboard is busy, retry it or export a PNG and insert the file in the destination.

## An update is blocked or does not apply

1. Check the version and message in the gallery footer.
2. If you see **Update ready**, finish any open capture and save and close editors. With automatic installation enabled, SnipNation can then apply the update. You can also choose **Restart to update**.
3. If you see **Automatic updates blocked**, the PC may prevent the installed updater from running, for example by restricting executables in user-writable locations. On a managed PC, follow your organization's software deployment process. An administrator can use the appropriate installer from the [official release page](https://github.com/philipthamm/SnipNation/releases).
4. If the check or download itself fails, retry when GitHub is reachable. See [Updates](https://github.com/philipthamm/SnipNation/wiki/Updates) for the status messages and manual update steps.

## I still need help

Search [open issues](https://github.com/philipthamm/SnipNation/issues) for the symptom. In a new report, include the app version and update channel from the gallery, what you clicked, what you expected, and what happened. Include the number of displays and their scaling if capture or snapping is involved. Reproduce the issue with shareable sample data before attaching a screenshot.
