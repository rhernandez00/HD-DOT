# Pipeline, from acquisition to NIfTI

We designed the pipeline to simplify acquisition and make reconstructed HD-DOT images available for downstream analysis in software that reads NIfTI. The workflow spans preparation, acquisition, and processing.

1. **Acquire.** Record HD-DOT signals and stimulus events, take photos with and without the cap for photogrammetry, and use a segmented anatomical MRI of the dog.
2. **Register and reconstruct.** Locate the tiles and anatomical landmarks in the point clouds, register the optode geometry to the MRI-derived head mesh, and use that geometry to reconstruct the optical recordings as mesh-based HD-DOT images.
3. **Export.** Resample the reconstructed images onto a voxel grid and assemble the volumes into 4D NIfTI time series for downstream analysis.

### Acquire and prepare

We recorded optical data at 12.5 Hz using the Gowerlabs LUMO system and LUMOX acquisition software. The custom GA00279 patch had 12 docks, with three sources and four detectors on each tile. After each recording, we photographed the dog with and without the cap to capture the tile positions and the head geometry.

We manually segmented Odin’s anatomical MRI into scalp, skull, cerebrospinal fluid, gray matter, and white matter. We used the segmentation and five landmarks (post-nasion, inion, left and right pre-auricular points, and vertex) to build the head mesh with DOT-HUB’s `DOTHUB_makeMesh`.

### Register and reconstruct

We scaled the two photogrammetry point clouds to their physical dimensions using the known distances between sticker markers. In CloudCompare, we aligned the cap-off cloud to the MRI-derived template, then aligned the cap-on cloud to the cap-off cloud. The resulting source and detector coordinates share the mesh coordinate system.

We used DOT-HUB to preprocess the optical recordings and convert them to changes in oxygenated and deoxygenated hemoglobin (HbO and HbR) using the modified Beer–Lambert law. The manuscript reports a 0.016–0.5 Hz filter for the study. The checked-in [preprocessing script](../functions/preprocessRun.m) passes cutoffs of 0 and 0.5 Hz to the filter. DOT-HUB reconstructs the preprocessed signals on the registered mesh and stores the result in `.dotimg` files.

### Export to NIfTI

We resampled the reconstructed HbO and HbR data from the mesh onto a voxel grid and assembled the volumes into 4D NIfTI time series. This makes the optical data available to fMRI analysis software that reads NIfTI.

The [tile layouts](layouts/) describe the acquisition hardware. The [shared MATLAB functions](../functions/) include [optical recording conversion](../functions/lufr2nirs.m), [mesh-to-volume conversion](../functions/mesh2nifti.m), and [4D NIfTI export](../functions/mesh4D2nifti.m).

### Workflow diagrams

![HD-DOT data processing from acquisition and localization to NIfTI export](images/data-processing.png)

![Expected data folders and intermediate files for the processing scripts](images/data-folder-structure.png)

[Detailed workflow and file organization](https://github.com/rhernandez00/HD-DOT/wiki/Pipeline) · [Canine cap](../canine-cap/)
