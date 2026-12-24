[日本語](./README.md) | **English**

# Pixel Rain

I just wanted to see lots and lots of assets.

A page where 20,000 pixel art sprites (4,000 subjects in 5 art styles) fall from the sky at random.

**▶ [View it in your browser](https://kumi0708.github.io/pixel-rain/)**

[![Pixel art sprites falling down the screen](./assets/preview.png)](https://kumi0708.github.io/pixel-rain/)

## How to play

- Watch: new sprites are swapped in about every 2 seconds. When they hit the ground, they crumble into pieces of their own artwork.
- Move your cursor close: wind blows the sprites out of the way. Swipe quickly for a strong gust.
- Use the buttons at the bottom to choose how many sprites fall and in which art style. Press Space to pause. The buttons are in Japanese.

## Run it locally

There is no build step and no server. Download the repository and open `index.html` in your browser.

You can tune the motion by editing these values in `index.html`.

| Value | What it changes |
| --- | --- |
| `POWER` | Number of sprites and their speed |
| `PIECES_ACROSS` | How finely sprites crumble |
| `GRAVITY` | How fast the pieces fall |
| `WIND_RADIUS` | How far the wind reaches |
| `WIND_FORCE` | How strong the wind is |

## About the sprites

All sprites come from [Pixel Grove](https://github.com/goemon-labs/pixel-grove) by goemon-labs. They are drawn by JavaScript code, not image files. To look up individual sprites, visit the [Pixel Grove catalog](https://goemon-labs.github.io/pixel-grove/).

## License

[CC0 1.0](./LICENSE). Free to use, just like Pixel Grove.
