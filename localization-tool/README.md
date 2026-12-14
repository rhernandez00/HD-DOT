# Localization tool

We built [App_3DLocator](App_3DLocator.mlapp) in MATLAB App Designer to locate tiles in 3D point clouds produced by photogrammetry. The [sticker design](../tile-localization-system/) gives the app reference colors for locating each tile and a code for identifying it.

![3D Locator interface showing the scan, an isolated tile, color filtering, and manual marker placement](images/3d-locator-interface.png)

*The app shows the full scan, an isolated tile, and the candidate marker points after color filtering. The Custom Tile panel allows manual marker placement.*

## Run in MATLAB

Set the MATLAB Current Folder to the repository root, then run the following commands.

```matlab
addpath('functions', 'localization-tool');
App_3DLocator
```

## Locate tiles in a point cloud

| Stage | What the tool does |
| --- | --- |
| Load the scan | Reads a photogrammetry point cloud in PLY format. |
| Locate the markers | Groups points by color, clusters the matching points, and uses the cluster positions to find candidate tiles. |
| Identify the tile | Reads the four-dot color code and stores the tile number and marker coordinates. |
| Save the localization | Saves the session as a MATLAB `.mat` file for the next processing step. |

The field-of-view sliders let us isolate one tile at a time. We compare points against a saved, sampled, or custom RGB template and adjust the similarity threshold to bring out the three marker clusters. If a marker needs manual placement, we can set its coordinates in the Custom Tile panel. We can also override a detected tile ID before saving the localization.

## Pass the geometry to reconstruction

1. Locate reference stickers in the cap-on and cap-off clouds and use their known marker spacing to correct the scale.
2. In CloudCompare, align the cap-off cloud to the MRI-derived template and the cap-on cloud to the aligned cap-off cloud.
3. Reopen the aligned cap-on cloud in the app and locate the tiles in template coordinates. The companion scripts can apply scale correction and write an updated JSON tile layout. The [pipeline](../pipeline/) uses the layout and a separate source-and-detector position CSV (`_pos.csv`) to convert the optical recordings.

[Scale correction](transformCloudToRealWorld.m) · [JSON layout export](tiles2JSON.m) · [Tile layouts](../pipeline/layouts/) · [Detailed tool workflow](https://github.com/rhernandez00/HD-DOT/wiki/MATLAB-Localization-Tool)
