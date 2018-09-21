Sketching...

**2D:** 2D games and user interface in 3D games most often use coordinate system that match the pixels on the screen. In this system, X grows left and Y grows down.

X is width, Y is height and Z is depth: This system preserves screen as XY plane, and Z as third dimension extends screen to 3D. Two common variations are: (1) Z grows forward, and (2) Z grows backward. The difference is that in first case, coordinate system is left-handed and in second case it is right-handed. Many 3D modeling software use the second case.

X is width, Y is depth and Z is height: This system is familiar in games that happen in some sort of "map". XY plane forms the map, and Z extends it by giving height.

- - -

Where coordinate system affects?

At least it affects to asset loading. Assets using different conventions need to be converted to make them point to correct directions.

Inside the game, it is just an agreement, which direction each coordinate points. It mainly affects to camera positioning and controls (which vector is forward, which vector is left, what is the rotation axis).
