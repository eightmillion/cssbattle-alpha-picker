# α picker

Find a short CSS hex color that matches a target on a solid background. Open `index.html` in your browser. No build step, dependencies, or server required.

Enter a target and background as three or six hex digits, or use the color swatches. Click any shorthand code to copy it. If the browser blocks clipboard access, the code is selected for manual copying.

## Example

Try `#F3E8D2` over white. Both `#db75` and `#edba` blend to approximately the same cream. Either saves two characters. Change the background and the two colors diverge.

## How it works

The picker composites all 65,536 `#RGBA` values in a 256 × 256 canvas and keeps the closest match at each of the 16 opacity levels. It ranks results by squared RGB error, then shorter code, then higher opacity. Opaque results use `#RGB`. Savings are relative to six-digit hex.

Channel differences are the rendered value minus the target. An exact match means all three differences are zero in your browser's canvas. CSS painting can round differently, so check the result in CSSBattle.

## License

MIT
