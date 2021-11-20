Telegram Desktop and DIBgram use a multitude of icons in various places. 

Importing a Telegram Desktop icon to DIBgram is as simple as screenshotting the icon, cropping it and adding it to the folder in which you want to use it. **Wait, wait, wait! It isn't that simple.**

Screenshotting won't yield good quality, so you need to get it from the [GitHub repository](https://github.com/telegramdesktop/tdesktop/tree/dev/Telegram/Resources/icons/). Icons in DIBgram should also be placed in a central folder to make it clean.  
Is it as simple as that? No.

Icons in Telegram Desktop are in **raster** format, composed of two colors: black and white.  
However, DIBgram uses **vector** icons, because of several reasons:
- We cannot change the color of raster images using CSS, and using JS is inefficient.
- Vector graphics are lighter, and you want a web app to be as light as possible. (Just like you want a spacecraft to be as light as possible)
- Vector graphics scale better than raster graphics.

But how can we get a vector icon?
There are two ways:
- Convert the raster icon to a vector icon using a conversion tool (recommended)
- Design the icon from scratch and use the raster as the base (only when the icon is very small)

## Converting from raster to vector

You can use an online tool called [PNG to SVG](https://pngtosvg.com).

How to use
- Find the icon from https://github.com/telegramdesktop/tdesktop/tree/dev/Telegram/Resources/icons/ and download it (Use the x3 version)
- Scroll down and find the file selector. Open the raster icon.
- Decrease the number of colors to 2
- Click on the black color swatch to activate the color picker. Then click a completely black area on the left picture. Do the same with white. This ensures the boundary between black and white is correct.
- Adjust the 'simplify' value and click the 'Generate' button. Repeat this until the result is good. Too low simplification and the edges become jagged, or too high and the corners become too round.
- Click the black color swatch on the right side. From the color picker, click the empty color below at the bottom left corner.  
  ![empty color](https://user-images.githubusercontent.com/67197540/142729570-7f6f1d55-677f-4af8-8008-4bf35145c2b5.png)
- Click on 'download SVG' and save the file to `src/dibgram/ui/icon`. Make sure you rename the file to the icon name. (raster file name, excluding `@3x.png`)
- Open the file in a text editor. Towards the end of the file, remove the `fill="#ffffff` attribute, then save the file.

## Designing the icon from scratch

You can use a vector image editor to design the icon from scratch.

> Hint: You can paste the raster image to the editor to ease your work. Delete it before saving.

Make sure you save as an `.svg` file.  
Open the file in an editor, and remove unneeded parts from the SVG file: (if they are present)
- XML version tag (`<?xml version="1.1" ...`)
- Comments
- `xmlns`, `version` and similar attributes
- `<style>` tags (move them to inline styles)
- `id` and `class` attributes
- `<g>` tags without any attributes

## Using the icon

After you've saved the vector icon, go to `icons.js` in the same folder as the `svg` file, and include the `svg` file in that file. You'll know how when you look at the file. (just make sure they are alphabetically sorted)

Then import the icon where you want to use it, then render it with this JSX:
```jsx
<span className="some-icon-class" dangerouslySetInnerHTML={{__html: icon}}/>
```
And this SCSS:
```scss
.some-icon-class {
    display: inline-block;
    
    svg {
        width: 24px; // Change this size according to your needs
        height: 24px;
        fill: var(--theme-color-themeColorForTheIconFg); // Make sure you change this color. You may instead need to use stroke-color on the right element.
    }
}
```





