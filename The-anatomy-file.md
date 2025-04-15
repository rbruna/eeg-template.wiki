The anatomy files, stored (partly) in <code>template/anatomy/</code> and (complete) in <code>template/headmodel/</code>, contain all the anatomical information of the template used: pseudo-anatomy, transformation between coordinates systems, tissue probability maps, tissue masks, and boundary meshes. The file format is identical to that of the anatomy files in the MEEG analysis pipeline.

The name of the anatomy file contains information about the anatomy (ICBM-NY), when in the <code>template/anatomy/</code> folder, and about the anatomy and source model, when in the <code>template/headmodel/</code> folder. The use of two files allows to reuse the same anatomy with different source models, for example a volumetric source model and a surface-based source model.

The structure of the first (partial) file in the <code>template/anatomy/</code> folder is as follows:
* <code>subject</code>: String containing the anatomy identifier.
* <code>mri</code>: A FieldTrip MRI structure object, containing the anatomy, the tissue probability maps, and the generated masks.
* <code>landmark</code>: A structure containing the anatomical landmarks (fiducial points) for the AC-PC and Neuromag [[coordinate frames]].
* <code>transform</code>: A set of transformation matrices to convert between [[coordinate frames]].
* <code>mesh</code>: A set of FieldTrip surface meshes containing the three boundaries of the BEM model. This field is added in step 4a.
* <code>scalp</code>: A FieldTrip surface mesh containing a high-resolution rendenr of the skin-air interface, for visualization and electrode realignment. This field is added in step 4a.

When the source model is added (step 4b) and the file is saved in the <code>template/headmodel/</code> folder contains, in addition to the above:
* <code>grid</code>: The source model, in native space. This field is added in step 4b.
* <code>headmodel</code>: The BEM solution (sources-to-head matrix) for the head and source models. This field is added in step 5.
