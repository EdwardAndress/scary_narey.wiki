# Workflow

The workflow is basically as follows:
* Draw sprite components
* Combine components into animations and export individual frames
* Combine frames into a Phaser-friendly sprite sheet

# Tools

Development is being done on Macs. Fortunately the selection of tools is catching up somewhat with Windows. With reference to the list above, we have used the following:

* PikoPixel or GIMP
* Spriter, free edition
* TexturePacker, paid version (free 7 day trial available).

## Sprite Drawing/Design

PikoPixel is a decent, simple tool but it's not possible to automatically export all layers into separate .png files for import into Spriter. For that reason, we tried GIMP, using this tutorial to set it up for pixel art: https://www.youtube.com/watch?v=oAaoh49yf5A. The bit about getting the palette editor window working was fiddly and took a couple of re-starts. For some reason the buttons grey out unless it's undocked from the other tool windows, but otherwise it's a good guide.

Also note that you need to find the actual 1x1 pixel brush size when using the pen tool. It's hidden way down the brush selection panel. The one at the top which looks like it's 1x1 is actually 3x3. If you find that your pen size and grid size don't match when set to the same value, this is probably why.

One advantage of GIMP is it allows sprites to be drawn larger than needed, then shrunk, which according to some pixel art tutorials is de rigueur. 

Amazingly, GIMP doesn't include an option to export all layers. This is a shame as it was the main purpose of trying it. Fortunately this (https://github.com/khalim19/gimp-plugin-export-layers/tree/master/export_layers) sorted the problem, though it was necessary to use the (very easy) manual install instructions. The installer didn't work. 

## Animations

So far, Spriter free edition has been enough. This guide was enough to build a basic animation:

http://www.brashmonkey.com/spriter_manual/getting%20started.htm

## Creating a Sprite Sheet

This needs the full version of TexturePacker, though there's a week's trial. It exports to Phaser 3's own PNG/JSON format. It's very easy and the tutorial here (https://www.codeandweb.com/texturepacker/tutorials/how-to-create-sprite-sheets-for-phaser3) includes one of the more helpful guides on actually getting to grips with Phaser code.

