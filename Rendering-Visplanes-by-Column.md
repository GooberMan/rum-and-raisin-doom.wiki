## But first, a bit of theory

Everyone knows what a **polygon** is, yeah? You learn about these in school. It's just an N-sided shape. In real-time computer graphics, triangles are the most commonly used form of polygon. Here's a polygon we prepared earlier, texture mapped with some perspective to give you the impression of depth.

![](https://i.imgur.com/2hTWXTK.png)

But let's expand our understanding of a polygon. If you were to pick any point on the polygon and draw a line directly out from it in 3D space, this is what is known as a **normal**. Another mathematical construct that uses a normal is a **plane**. A plane is a two-dimensional surface that expands infinitely far. Just as Doomguy would see if he were standing in infinity.

![](https://i.imgur.com/v7gADnF.png)

A plane in 3D space is defined as a normal and a distance from the origin. In Doomguy's world, the floor plane there is the sector floor height and a normal pointing directly up in to the sky.

Remember how we started off talking about a polygon? With this in mind about a plane, you can thus define a polygon as a set of constraints on a plane. Or, in other words, extend your polygon edges out to infinity and you have a plane.

![](https://i.imgur.com/ldDaStu.png)

So how does a polygon get processed by a rendering engine? Simple. It constructs **scanlines** from your polygon. For each row of pixels on your screen, it works out the beginning and ending pixels that a polygon overlaps and fills it in with whatever you choose. In our case, perspective-corrected texture data.

![](https://i.imgur.com/gEnmbf3.png)

This is essentially what a **visplane** is. Short for **visible planes**, it is simply the Doom engine's way of providing constraints on floor and ceiling planes for rendering purposes.

## Visplanes, and how they're rendered in the original code.

Coming soon...