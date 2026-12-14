# Find 2D Lag Instantly in Godot 4.8

A small Godot 4.8 project demonstrating how to compare the rendering cost of 200 enemies
and 24 layers of fog directly in the 2D editor.

Open `src/dungeon/dungeon.tscn` and enable `Show Information` and `Show Frame Time` from
the 2D editor's `View` menu.

Use the eye icons in the Scene dock to hide `Enemies` and `LayeredFog` one at a time.
Watch how the draw calls and GPU time change. With `LayeredFog` hidden, show `BakedFog`
to see how the same fog performs as a single image.

The `assets` folder contains the artwork. The `src` folder contains the scenes, tileset
and fog material.
