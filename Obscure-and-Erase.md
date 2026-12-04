Use **Obscure** to make a detail less legible in a finished image. Use **Eraser** to paint over a distracting mark on a mostly flat background. Both tools add editable annotations to the screenshot.

## Obscure a region

1. Open a gallery screenshot and choose **Obscure** in the left toolbar.
2. Choose a preset. The preview shows the method and its relative strength. Options include general blur, Gaussian blur, box blur, horizontal blur, vertical blur, and pixelation.
3. Draw a rectangle around the entire detail. Allow enough space at the edges so parts of letters or other clues stay inside the region.
4. Right-click the new element and choose **Settings**. Change the **Filter** or **Strength** and inspect the effect on the image. Use a small positive pixel value for a light effect or a larger one for stronger obscuring. Zero leaves the area unchanged.
5. Apply the style and export a copy. Inspect the exported image at full size.

![Obscure presets showing blur, pixelation, and directional filters over sample text](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/presets-obscure.png)

*For example, obscure a sample identifier in a screenshot so readers focus on the steps around it.*

## Paint over a small distraction

1. Choose **Eraser** and pick a stroke width.
2. Drag over the unwanted mark. The stroke uses the screenshot's dominant background color.
3. Undo and choose a different width if the stroke covers too much. Use **Select** to reposition or remove an existing stroke.

![Eraser in the editor previewing a stroke painted over part of the sample document](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/editor-eraser.png)

The eraser works best on uniform backgrounds. Over a gradient, photo, or patterned area the painted stroke may remain visible. Try cropping the area or obscuring it instead.

## Share a reviewed image

Blur and light pixelation can leave information recognizable. If the region contains confidential text you can remove entirely, [crop it out](https://github.com/philipthamm/SnipNation/wiki/Crop-Copy-and-Export). Open and review the rendered export before you send it. The original pixels are still present in the editable gallery item, so send the verified export file instead of the gallery's original file or edit data.
