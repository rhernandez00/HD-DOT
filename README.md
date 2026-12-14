# High-density diffuse optical tomography (HD-DOT) in dogs

We designed this workflow to connect HD-DOT data acquisition to the tools already used for fMRI analysis. It combines optical recordings, photogrammetry, and the dog's segmented anatomical MRI, then exports reconstructed images as 4D NIfTI time series.

The initial study goal was to compare HD-DOT and fMRI in Odin and Kun-kun using the same auditory paradigm, focusing on signal quality and consistency of localization.

## Project sections

1. **[Pipeline, from acquisition to NIfTI](pipeline/)** — The full workflow for acquiring HD-DOT images in dogs, from recording and tile localization through mesh-based reconstruction and NIfTI export.
2. **[Canine cap](canine-cap/)** — A prototype cap designed for dogs to hold the tiles that contain the light sources and detectors.
3. **[Tile localization system](tile-localization-system/)** — Color-coded stickers that make each tile identifiable and locatable in a 3D point cloud reconstructed from photographs.
4. **[Localization tool](localization-tool/)** — A MATLAB App Designer tool that processes photogrammetry point clouds and locates and identifies tiles from their sticker markers.

![Odin and Kun-kun wearing the prototype HD-DOT cap](canine-cap/images/OdinAndKunkun.jpg)

[Project wiki](https://github.com/rhernandez00/HD-DOT/wiki) · [Shared MATLAB functions](functions/) · [Untested sample files](https://nc.elte.hu/s/SFf2T2SkeArYfqJ)
