# Scanline Colors

A GB Studio (4.3+) engine plugin for Game Boy Color that changes palette colors part-way down the screen: smooth vertical gradients or hard color changes at any scanline.

<img src="Scanline%20Colors/screenshots/before.png" width="360"/><img src="Scanline%20Colors/screenshots/after.png" width="360"/>

## How to use

- Copy the `Scanline Colors` folder into your projects `plugins` folder
- Use the Event `Set Scanline Color` to ... set up... the scanline color
- Use the Event `Enable Scanline Colors` to enable what you just set up

## Events

- **Set Scanline Color**: from screen line *Start Y* (0-143), either fade from the *From* color to the *To* color by *End Y* (Gradient ticked), or switch to the *From* color in one go (Gradient unticked). The color is held until the next change. Setting the same Start Y again replaces that change. Up to 16 changes at once; once all 16 are in use, further Set events are ignored until you Clear some.
- **Clear Scanline Colors**: remove all changes, or only the one starting at a given Start Y. The effect stays on.
- **Enable Scanline Colors**: turn the effect on. Changing scene turns it off again, so enable it in each scene that uses it. Your changes are kept between scenes.
- **Disable Scanline Colors**: turn the effect off and put the scene's own palette colors back. Your changes are kept, so Enable brings them back.

## Project Settings

In **Project Settings > Scanline Colors** choose:

- **Palette color to change**: Color 1 (Lightest) to Color 4 (Darkest). Sprites have no Color 3 in GB Studio, so with Color 3 only background palettes change.
- **Background palette 1-8** and **Sprite palette 1-8**: which palettes are changed (default: background 1-4).

These were are part of project settings rather than the events for better performance, and more functionality.

## Motivations

- I just wanted to create full screen gameboy color art, using a gradient for the sky, with a different gradient for the sea of one full screen image.

## Limits

- Performance can be bad, this is intended for art/cutscenes/lesser interactive moments rather than gameplay. The more color changing happening the worse the performance, so use it very lightly in gameplay segments, if at all.


## Credits

Based on [Background Gradient FX](https://github.com/pau-tomas/gbs-bg-background-gradient-plugin) by Pau Tomàs (MIT). `engine/src/core/interrupts.c` is based on GB Studio's own file (MIT, Chris Maltby). Released under the MIT License, see `LICENSE`.
