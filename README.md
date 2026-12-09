# ascii-bloom

A soft plush flower drawn entirely out of letters. It spins in 3D in a pastel sky, with drifting letter clouds, twinkles and a sleepy little cloud buddy holding a star.

<p align="center">
  <a href="https://ascii-bloom-plum.vercel.app"><img src="media/spin.gif" width="300" alt="A pink plush flower made of ASCII characters, spinning"></a>
</p>

<p align="center">
  <a href="https://ascii-bloom-plum.vercel.app"><b>Open it live</b></a> &nbsp;·&nbsp;
  <a href="https://stongeren.github.io/ascii-bloom/">GitHub Pages mirror</a> &nbsp;·&nbsp;
  <a href="https://ascii-bloom-plum.vercel.app/peony.html">The peony version</a>
</p>

It started as a joke. I saw a rotating ASCII Christmas tree, looked at the plush flower on my desk and thought it needed the same treatment.

## How it works

- The flower is a cloud of about 40,000 points: five puffy petals with a top and bottom skin, a bobbly dome in the middle, a thick stem and one stitched leaf.
- Every frame the points are rotated, projected onto a grid of character cells and depth-tested, so only the front-most point in each cell wins.
- The light on each point picks a character from `" .,:;~=+*xo%#@"`, from dim to bright. The point's colour tints the character.
- A blurred copy of the canvas gives it the soft glow.

No libraries and no build step: one HTML file with plain canvas 2D.

## Run it

Open `index.html` in a browser. Drag to spin the flower yourself.

`peony.html` is the first version, a peony with the source code typing itself underneath.

## License

MIT
