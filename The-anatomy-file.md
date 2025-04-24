The anatomy files, stored (partly) in `template/anatomy/` and (complete) in `template/headmodel/`, contain all the anatomical information of the template used: pseudo-anatomy, transformation between coordinates systems, tissue probability maps, tissue masks, and boundary meshes. The file format is identical to that of the anatomy files in the MEEG analysis pipeline.

The name of the anatomy file contains information about the anatomy (ICBM-NY), when in the `template/anatomy/` folder, and about the anatomy and source model, when in the `template/headmodel/` folder. The use of two files allows to reuse the same anatomy with different source models, for example a volumetric source model and a surface-based source model.

The structure of the first (partial) file in the `template/anatomy/` folder is as follows:
* `subject`: String containing the anatomy identifier.
* `mri`: A FieldTrip MRI structure, containing the anatomy, the tissue probability maps, and the generated masks.
* `landmark`: A structure containing the anatomical landmarks (fiducial points) for the AC-PC and Neuromag [[coordinate frames]].
* `transform`: A set of transformation matrices to convert between [[coordinate frames]].
* `mesh`: A set of FieldTrip surface meshes containing the three boundaries of the BEM model. This field is added in step 4a.
* `scalp`: A FieldTrip surface mesh containing a high-resolution rendenr of the skin-air interface, for visualization and electrode realignment. This field is added in step 4a.

When the source model is added (step 4b) and the file is saved in the `template/headmodel/` folder contains, in addition to the above:
* `grid`: The source model, in native space. This field is added in step 4b.
* `headmodel`: The BEM solution (sources-to-head matrix) for the head and source models. This field is added in step 5.
