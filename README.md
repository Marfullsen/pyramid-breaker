# Pyramid Breaker

A 2D tap game. Smash the base of a stone pyramid, watch it crack, shatter and fall, and keep going until only the golden capstone is left.

## How to play

1. Tap the glowing bottom layer. Cracks spread from the spot you hit.
2. Keep tapping until the layer shatters and the pyramid drops down.
3. Tap the new base, and repeat until only the capstone remains.

The pyramid has 8 layers, so you break 7 of them. Wider layers are tougher: the first takes 5 hits and the last takes 2, for 26 hits in total.

When you win, the game shows your total taps (misses included) and your time since the first tap.

## Controls

| Action | Input |
| --- | --- |
| Hit the base | Tap or click the glowing layer |
| Hit the base (keyboard) | Space or Enter |
| Restart | "Play again" button on the win screen |

## Features

- Cracks, flying rubble, dust and screen shake
- Falling and bouncing when a layer breaks
- Sound effects generated in the browser, with no audio files
- Vibration on devices that support it
- Day and night desert themes that follow your system setting
- Fits phone and desktop screens

## Running the game

No installation or build step is needed. Open `index.html` in any modern browser.

The only external resource is the Grenze font from Google Fonts. Offline, the game uses a fallback font.

## Built with

HTML, CSS and plain JavaScript, using the Canvas 2D and Web Audio APIs.

## Customizing

- `ROWS` sets the number of layers (keep it at 2 or more).
- `need()` sets how many hits each layer takes.

## Troubleshooting

No sound on an iPhone? Check that silent mode is off.
