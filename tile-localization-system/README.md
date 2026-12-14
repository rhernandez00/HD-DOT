# Tile localization system

The workflow uses photos taken in two configurations. The cap-on point cloud captures the positions of the tiles. The cap-off point cloud provides access to anatomical landmarks for registration. The [MATLAB localization tool](../localization-tool/) processes the resulting point clouds.

## Photogrammetry

After each acquisition, we took 12–25 photos of the dog from different angles, with and without the cap. We processed the photos with AliceVision to reconstruct two 3D point clouds per session and exported both in PLY format.

![Photographs of the dog from several angles and the resulting 3D point cloud](images/photogrammetry.jpg)

*Photographs from multiple viewpoints are used to reconstruct the point cloud.*

## Sticker design

We designed hexagonal stickers with two sets of markers. The magenta, yellow, and cyan markers near the corners provide reference points for localizing the sticker in 3D. We positioned each marker over a source and used the magenta marker to align the sticker with source A. The known distances between the three markers provide a scale reference for the point cloud. Four inner dots encode the tile number in base 3, so the software can tell tiles apart.

![Stickers on the tiles, the three corner markers, and the four digits of the tile ID](images/sticker-markers.png)

*The corner markers locate the tile. The four central dots encode its ID in base 3.*

The design builds on a color-marker approach that Sruthi Srinivasan shared with us, which used triangular stickers with color-based edge detection.

[Printable sticker sheet](stickers.pdf) · [Editable sticker artwork](stickers.ai) · [Photogrammetry and sticker diagrams](https://github.com/rhernandez00/HD-DOT/wiki/Cap-and-Localization#photogrammetry-and-stickers)
