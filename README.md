# peel-the-earth-game

A first-person browser game: peel the grass off a meadow with your own hands, sell the strips and buy upgrades.

## Run it

The page loads its images with `fetch`, so open it through a local web server rather than as a file:

```
python3 -m http.server 8000
```

Then visit http://localhost:8000. It needs WebGL 2 and an internet connection (three.js 0.149 and the fonts load from a CDN). There is no build step.

## Controls

| | Computer | Phone |
|---|---|---|
| Peel | Hold the mouse button, E or Space | Hold Peel |
| Look | Mouse | Drag |
| Walk | W A S D, Shift to go faster | Left pad |
| Shop | B | Shop button |
| Picture quality | Q | Button on the start screen |

Coins, stored peels and upgrades are saved in the browser's local storage.

## Files

- `index.html`: the whole game
- `sky.jpg`, `grass.jpg`: the meadow panorama and ground texture, re-encoded from the three.js example textures (`spruit_sunrise_4k.hdr.jpg` and `terrain/grasslight-big.jpg`)
- `globe/`: the first version, where you peel a 3D globe layer by layer. Its images are re-encoded from the example images in the three-globe package
