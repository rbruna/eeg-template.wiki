This code is based on the section 2 (source reconstruction) of the MEEG analysis code, which uses our different coordinate frames. Although, as the anatomy is based on a template on MNI space, three of the coordinate systems are identical (see below), the code here also considers all four coordinate systems are different. This will, firstly, allow for a direct sharing of functions and scripts between the MEEG analysis repository and this one, and, secondly, keep the door open for the use of different, not MNI-based, template anatomies.

All four coordinate systems are RAS (right-anterior-superior), meaning that:
* The first coordinate is lateral, increasing towards the right.
* The second coordinate is antero-posterior, increasing towards the front (anterior direction).
* The third (and last) coordinate is inferio-superior (axial), increasing towards the up (superior) direction.

Nevertheless, the coordinate systems differ in where the origin the coordinates is, and how "lateral", "anterior" and "superior" axes' directions are defined.

For a more complete revision of different coordinate systems used in neuroimage and neurophysiology, please refer to [FieldTrip documentation](https://www.fieldtriptoolbox.org/faq/source/coordsys/).

# Native coordinate system

This is the original coordinate system of the image, and depends solely on the configuration defined by the technician when acquiring the image. Usually the origin of coordinated is located around the center of the head, and the axes are defined roughly towards the RAS directions.

The transformation matrix between voxel coordinate and native coordinates (sometimes called "real world coordinates") is stored in the <code>transform</code> field of the FieldTrip's MRI object, as well as a the <code>vox2nat</code> (voxels to native) transformation in the <code>transformation</code> field of the _[[anatomy|The anatomy file]]_ file.

To facilitate the combination of the outputs of the processing pipeline (tissue probability maps, masks, surfaces, and source models), everything in the _[[anatomy|The anatomy file]]_ file is stored in native coordinates, although sometimes the image is temporary transformed into other coordinates systems for specific analyses.

# AC-PC coordinate system

The AC-PC coordinate system defines a more precise origin of coordinates and more precise directions for the axes, which allows a better "stacking" (although not direct comparison) of MRIs from different individuals.

The coordinate system is based in three landmarks (fiducial points):
* The _[anterior commissure](https://en.wikipedia.org/wiki/Anterior_commissure)_ (AC), a white matter tract connecting the two hemispheres near the fornix.
* The _[posterior commissure](https://en.wikipedia.org/wiki/Posterior_commissure)_ (PC), a white matter tract connecting the two hemispheres on the top of the cerebral aqueduct.
* A point located in the inter-hemispheric space, and superior to AC and PC.

![AC-PC](https://github.com/user-attachments/assets/43ecef70-77d7-4fba-b582-c77793c42050)

These three landmarks are stored in the <code>landmark.acpc</code> field in the _[[anatomy|The anatomy file]]_ file, as <code>ac</code> (anterior comiissure), <code>pc</code> (posterior commissure), and <code>xzpoint</code> (inter-hemispheric point). The position of the landmarks is stored in units of voxeles.

These three points allow for the definition of a 3D coordinate system, where the origin is located at the AC, the antero-posterior direction goes though the AC and the PC (increasing towards the front, as it is a RAS coordinate system), the inferio-superior direction goes through the inter-hemispheric line (utilizing the inter-hemispheric point and increasing towards the top), and the lateral axis is perpendicular to these two other axes (and increasing towards the right).

The transformation matrix between voxel coordinate and ACPC coordinates built using this approach is stored as a the <code>vox2acpc</code> (voxels to AC-PC) transformation in the <code>transformation</code> field of the _[[anatomy|The anatomy file]]_ file.

One of the advantages of this coordinate system is that is is similar to the MNI coordinate system (see below), as both share the same origin and axes definition. Providing data in AC-PC coordinates to functions that will transform the images into MNI space (as is the case of SPM12) reduces the chances of misalignment and errors.

# MNI coordinate system

The MNI coordinate system is defined in a similar fashion to the AC-PC coordinate system (origin in AC, antero-posterior axis passing through PC, inferio-superior axis going through the inter-hemispheric space), but includes a 12-degrees-of-freedom affine transformation, which escales the anatomy to closely match the MNI template (the ICBM-NY template, in our case). This transformation does not keep the distance (because of the scaling), but allows the identification of similar anatomical points between individuals (by utilizing MNI coordinates).

When using a real MRI volume, the transformation matrix between native space and MNI space is calculated in step 2, by applying the ''unified segmentation'' algorithm in SPM12, and used as starting point to assign tissue probabilities to the voxels in the volume. When using a template in MNI as starting point (the ICBM-NY, in our case), the original volume is in MNI coordinates, and the transformation matrix is the identity.

The transformation matrix between MNI coordinates and native coordinates is stored as a the <code>mni2nat</code> (MNI to native) transformation in the <code>transformation</code> field of the _[[anatomy|The anatomy file]]_ file. This transformation will be use to transform the source model, defined in MNI space, to individual (native) coordinates, in step 4b. The transformation between voxels and MNI coordinates is not stored, as it of no use through the pipeline.

# Neuromag coordinate system

The Neuromag coordinate system does not refer to the brain anatomy, but to the external head anatomy. As it does not require information about the inside of the head, it useful to realign anatomical information with real-time patient information, as for example during transcranial magnetic estimution, or to record the position of the electrodes during an EEG session.

The coordinate system is based in three (or ideally four) landmarks (fiducial points):
* The _[nasion](https://en.wikipedia.org/wiki/Nasion)_, located in the union of the nasal bones and the frontal bone.
* The _left and right preauricular points_, located at each side of the head, in the ear, just above each tragus.
* Optionally, the _[inion](https://en.wikipedia.org/wiki/External_occipital_protuberance)_, located in the occipital protuberance.

These three landmarks are stored in the <code>landmark.nm</code> field in the _[[anatomy|The anatomy file]]_ file as <code>nas</code> (nasion), <code>lpa</code> (left preauricular point), <code>rpa</code> (right preauricular point), and, optionally, <code>ini</code> (inion). The position of the landmarks is stored in units of voxels.

The first three points (nasion and both preuricular points) allow for the definition of a 3D coordinate system, where the lateral axis is defined as the line joining the two preauricular points (increasing towards the right), the antero-posterior axis is defined as the direction that goes through the nasion, and intersect the lateral axis perpendicularly (increasing towards the front), and the inferio-superior axis is perpendicular to these two other axes (and increasing towards the top).

The transformation matrix between voxel coordinate and Neuromag coordinates built using this approach is stored as a the <code>vox2nm</code> (voxels to Neuromag) transformation in the <code>transformation</code> field of the _[[anatomy|The anatomy file]]_ file.