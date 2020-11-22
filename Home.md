# Rum and Raisin Doom

Rum and Raisin Doom is a minimal source port based on Chocolate Doom that seeks to do one thing: Modernise the original software renderer. This wiki will go in to the theory and implementation details behind each decision and feature implemented.

# Current speed-up over a minimal high-res Doom renderer

![](https://i.imgur.com/n7Navw1.png)

# How to use Rum and Raisin Doom

For now, I am not providing builds. You can consider this an academic project (with very real results) until that changes.

Please direct yourself to the [Chocolate Doom wiki](https://www.chocolate-doom.org/wiki/index.php/Category:Build_instructions) for instructions on how to build from source, as everything there applies to Rum and Raisin Doom.

Note that Heretic, Hexen, and Strife are currently broken. I've not looked at their code at all except to ensure they compile and link.

# Mission Statement

Modernise for preservation. We're only interested on increasing the resolution of the software renderer and making it run efficiently on modern hardware. Advanced features are for other source ports.

The name "Rum and Raisin" was chosen for a very specific reason - it's still a kind of Chocolate, but it adds things that change the flavour and you may not like it.

# Why Things Are Done The Way They Are

[Transposed Backbuffer](https://github.com/GooberMan/rum-and-raisin-doom/wiki/Transposed-Backbuffer)

[High Resolution Backbuffer](https://github.com/GooberMan/rum-and-raisin-doom/wiki/High-Resolution-Backbuffer)

[Precalculated Lit Textures](https://github.com/GooberMan/rum-and-raisin-doom/wiki/Precalculated-Lit-Textures)

[Rendering Visplanes by Column](https://github.com/GooberMan/rum-and-raisin-doom/wiki/Rendering-Visplanes-by-Column)

# Who Am I?

I'm Ethan Watson. GooberMan, as the Doom community has known me for about 20 years. I've released [Cacoward-winning maps](https://www.doomworld.com/10years/bestwads/2003.php) (and even [runners up](https://www.doomworld.com/22years/best2.php)). My day job, however, has been making console games since 2003. Primarily an engine programmer these days, I've worked on licensed titles such as [Star Wars: The Force Unleased](https://en.wikipedia.org/wiki/Star_Wars:_The_Force_Unleashed) and original IP such as [Quantum Break](https://en.wikipedia.org/wiki/Quantum_Break). I started (finally) working on Rum and Raisin Doom to relax after a day's work on [Returnal](https://www.playstation.com/en-us/games/returnal/). I specialise in low-level optimisation and multithreading - two things that can really help make Carmack's original Doom renderer go BRRRR on modern hardware.

These things are normally written in third person. But this is Doom, and that kinda defeats the point don't you think?