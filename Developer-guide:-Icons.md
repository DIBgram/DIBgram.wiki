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
- Click on 'download SVG' and save the file to `src/dibgram/ui/icon`. Make sure you rename the file to the icon name. (raster file name, excluding `@3x.png`)
- Open the file in a text editor. Towards the end of the file, remove the `fill="#ffffff` attribute, then save the file.







