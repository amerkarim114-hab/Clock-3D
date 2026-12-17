<!-- ak-author -->
<p align="center">
  <a href="https://eng-amer-karim.vercel.app"><img src="author.png" width="88" height="88" alt="Eng. Amer Karim"></a><br>
  <a href="https://eng-amer-karim.vercel.app"><b>Eng. Amer Karim</b> — Senior 2027 · One Day or Day One</a>
</p>

---

# Clock

A clock movement you can wind, watch and take apart with the camera.

## What it does

- **A real gear train** - barrel 80, centre 64, third 60, fourth 50, escape 15, with 8, 8, 10 and 10-leaf pinions. Every wheel is cut at the same module, so the teeth mesh at the right centre distances.
- **The ratio is checked** - one beat a second, a 15-tooth escape wheel turning four times a minute, and a 240 to 1 reduction forward of the centre arbor. The centre arbor turns once an hour: that is the minute hand.
- **A Graham deadbeat escapement** - the anchor catches a tooth on each pallet and lets exactly one go per beat, so the train steps forward one tooth at a time and never runs backwards.
- **A pendulum** - two seconds a swing, and the escape wheel is released as it passes the middle.
- **Winding** - the Wind button adds power to the barrel. Power falls with every beat, the swing shrinks, and the movement stops when it runs out, the way a real clock does.
- **Slow motion** - drop to a sixteenth of speed to watch the pallets release the wheel.

## Controls

- Wind, Running / Stopped, Slow motion, Turn slowly
- Drag to orbit, scroll to zoom
- The movement panel explains the train and the escapement

## Built with

JavaScript, Three.js and WebGL. The gear geometry, the train, the escapement timing and the dial are written for this project.

## Author

Amer Karim

## Run it

Open index.html in a browser, or visit the GitHub Pages link.
