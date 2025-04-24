As in the MEEG analysis repository, the code is divided in steps. The generation of the EEG template includes X steps explained below.

# General considerations

This repository includes a folder for the code (`script/`) and a folder for the template data (`template/`, which serves a similar purpose to the `data/` folder in the MEEG preprocessing repository).

The EEG template generation is based on the New York Head ([ICBM-NY](https://www.parralab.org/nyhead/), see <sup>[[1]](#ref-1 "Huang, Parra & Haufe 2016 NeuroImage 140:150")</sup>), a tissue probability map (TPM) based on the ICBM 152 template, but extended to cover the jaw and neck. The TPM is provided in NIfTI format (`template/tpm/ICBM-NY_TPM.nii.gz`) compatible with [SPM12](https://www.fil.ion.ucl.ac.uk/spm/software/spm12/) segmentation tool (unified segmentation <sup>[[2]](#ref-2 "Ashburner & Friston 2005 NeuroImage 26:839")</sup>).

This TPM is used to generate a three-layer (using the inner skull, outer skull, and scalp as boundaries) head model. This head model is combined with a MNI-based source model and a standard or custom electrode definition (sensor model). The head model, source model, and sensor model are combined into the template lead field using a symmetric BEM by means of [OpenMEEG](https://openmeeg.github.io/) software <sup>[[3]](#ref-3 "Gramfort et al. 2010 BioMedical Engineering OnLine 45:9")</sup>.

The output of all the subsequent steps is stored in the `template/` folder.

# Generation of the anatomy (MRI-like) file (s1)
<em>Main article: [[Generation of the anatomy]]</em>

This code creates an MRI-like object similar to that used for the source reconstruction section in the MEEG analysis code. As the template head used here has no associated anatomy (only the tissue probability map is provided), a pseudo-MRI (what we call MRI-like) image is created, using the T1-weighted MRI provided with the ICBM 152 template for the upper part of the head, and a dummy anatomy generated from the different tissues (namely the probability of a voxel being part of the scalp plus the probability of it being part of the skull) to generate a FieldTrip MRI structure.

This MRI structure is combined with the tissue probability maps of the template, the position of the anatomical landmarks, and the transformation matrices (see [[coordinate frames]]), to build the _[[anatomy|The anatomy file]]_ file, which is stored in `template/anatomy/` under the name `ICBM-NY`.

# Generation of the binary tissue masks (s3)
<em>Main article: [[Generation of the binary tissue masks]]</em>

This code uses the MRI-like object generated in step 1 and generates binary masks for the different tissues of interest:
* _brain_, the union of gray matter, white matter, and cerebrospinal fluid. The outer boundary of this mask defines the _inner skull_ boundary in the 3-layer BEM model.
* _skull_, the union of the brain (as defined above) and the bone in the cranium. The outer boundary of this mask defines the _outter skull_ boundary in the 3-layer BEM model.
* _scalp_, the union of all tissues in the TPM. The outer boundary of this mask defines the _scalp_ boundary in the 3-layer BEM model.

The binary masks are generated from the tissue probability maps and the (pseudo-)anatomical image, and stored in the _[[anatomy|The anatomy file]]_ file with labels "Brain SPM", "Skull SPM" and "Scalp".

# Definition of the head and source models (s4)

Once the binary masks are generated, it is possible to use them to generate surface meshes demarcating thei boundaries between tissues. These meshes can then be used to solve a BEM forward model (see step 5 below), tipically with 1 (namely single-shell), 3, or 4 homogeneous compartments.

## Definition of the boundary surfaces (s4a)
<em>Main article: [[Definition of the boundary surfaces]]</em>

For the creation of the template EEG lead field at hand, we use a 3-layer BEM, with compartments brain (bounded by the dura, or _inner skull_ surface), skull (the cranium, from the dural surface to the cranium-soft tissue interface, or _outer skull_ surface), and scalp (the soft tissue external to the cranium, bounded by the skin-air interface, or _scalp_ surface). It is easy to observe that these three surfaces are the boundaries of the three binary tissue masks defined in the previous step.

The definition of the surfaces is based on the [[iso2mesh|https://iso2mesh.sourceforge.net/cgi-bin/index.cgi]] toolbox <sup>[[4]](#ref-4 "Fang & Boas 2009 ISBI 2009:1142")</sup>. The code is similar to that on the MEEG analysis repository, but using higher definition meshes for the surfaces, with 3000 vertices for the _inner skull_ surface, 5000 vertices for the _outer skull_ surface, and 3000 vertices for the _scalp_ surface. These surface meshes are stored as `mesh` in the _[[anatomy|The anatomy file]]_ file in `template/anatomy/`.

## Adaptation of the source model (s4b)
<em>Main article: [[Adaptation of the source model]]</em>

Although it is possible to generate a source model ex profeso for the BEM head model defined in the previous step, in this code we opted to use a standard source grid defined in MNI space. We provide two grids, which are defined in detail in the [[main article|Adaptation of the source model]], but briefly, consist of i) one volumetric grid, with 2459 sources organized an homogeneous grid with a spacing of 1 cm, and named `C3N-10mm`, and ii) a surface grid, generated from the FreeSurfer segmentation of the MNI single subject brain, with 8000 sources per hemisphere, and named `MNI-surface`. Both source models are located in `template/grid/`.

In this step, the selected source model is transformed from MNI space into template space using the corresponding transformation matrix in the _[[anatomy|The anatomy file]]_ file (`mni2nat`, see [[coordinate frames]]), guaranteeing the sources to be contained in the inner compartment (brain). The source model is stored as `grid` in the new ''anatomy'' file located in `template/headmodel`, adding the source model name to the template name (for example, `ICBM-NY_C3N-10mm` for the volumetric source model). The combination of the head model and source model is saved as a new file to allow the reuse of the BEM surfaces defined in the previous step with different source models.

## Generation of the electrode model (s4c)

In this step, we generate a sensor definition file that will be, in future steps, combined with the head model and the source model. The code reads an electrode definition (either a standard sensor definition included with FieldTrip, an `*.elc` file, or a [[sensor metadata|The sensor metadata file]]) file, and generates a [[sensor definition|The sensor definition]] file for each of the _[[anatomy|The anatomy file]]_ files in the `template/headmodel/` folder. The result is stored in `template/sens/`, with a file named after the head template, source model, and electrode defintion used (for example, `ICBM-NY_C3N-10mm_eeg1005` for the volumetric source model using the _five percent_ system (10-05) for electrode placement).

This file stores the position of the electrodes in an arbitrary [[coordinate frame|Coordinate frames]] (which can or cannot be Neuromag coordinates). This electrode definion will be, in a later step (step 6), realigned to match the related head definition (the ''scalp'' surface) in the _[[anatomy|The anatomy file]]_ file.

Please, note that, because of how the electrode model and the head model will be realigned in step 6, the electrode model must contain the definition of the Neuromag fiducials (nasion and preauricular points, see [[coordinate frames]]).

# Calculation of the BEM solution (source-to-head forward solution) using OpenMEEG (s5)
<em>Main article: [[Calculation of the BEM solution]]</em>

The BEM solution for the forward model (the lead field) can be divided into three parts: i) the solution for the head, defining how the potential propagates throught the different compartments and boundaries; ii) the solution for the sources, defining how the activity (primary current) of the sources affects the potential in the head; and iii) the sensor solution, defining how the potential in the head is measured by the sensors. These three parts are calculated separately and then combined, as detailed in the [[main article|Calculation of the BEM solution]].

In this step, the code uses [OpenMEEG](https://openmeeg.github.io/) to solve the first two problems (the head and source solutions) and then combines them. The resulting BEM solution is stored as `headmodel` in the _[[anatomy|The anatomy file]]_ file in `template/headmodel/`. These two matrices are calculated and combined without the addition of the electrode definition to allow the reuse of the calculations with different electrode systems, which usually vary on the number and position of the electrodes.

# Realignment of the electrode definition and the head model (s6)
<em>Main article: [[Realignment of the sensors and the head]]</em>

As mentioned when talking about the electrode model, electrode definitions are provided in an arbitrary coordinate frame. In some cases, the position of the Neuromag anatomical landmarks (nasion and preauricular points, see [[coordinate frames]]) is stored together with the position of the electrodes, and the complete set of positions can be transformed into Neuromag coordinates. In this case, it is possible to use the transformations defined in the _[[anatomy|The anatomy file]]_ file to transform the head and electrode models to a common space. Nevertheless, this transformation is usually inaccurate, as the definition of these landmarks is, up to some point, subjective.

This code provides an interactive tool, originally designed for the MEEG analysis repository, to manually modify the transformation between the head and electrode models. This allows for a precise positioning of the electrodes in the template head, which accounts, among other things, for differences in criteria between laboratories when placing the electrode cap. On the other hand, this is a manual tool, and therefore the result is subjective, and difficult to replicate exactly. Nevertheless, the transformation between coordinate frames is stored in the [[sensor definition|The sensor definition]] file, and can be imported to other files (allowing, for example, to use exactly the same transformation in two head models built using the same template head but different source models).

# Calculation of the total forward solution (lead field) (s7)
<em>Main article: [[Calculation of the lead field]]</em>

XX

# References
<sup><a name="ref-1">[1]</a></sup>: Huang, Parra & Haufe 2016 _NeuroImage_ 140:150. DOI: [[10.1016/j.neuroimage.2015.12.019|https://doi.org/10.1016/j.neuroimage.2015.12.019]].  
<sup><a name="ref-2">[2]</a></sup>: Ashburner & Friston 2005 _NeuroImage_ 26:839. DOI: [[10.1016/j.neuroimage.2005.02.018|https://doi.org/10.1016/j.neuroimage.2005.02.018]].  
<sup><a name="ref-3">[3]</a></sup>: Gramfort, Papadopoulo, Olivi & Clerc 2010 _BioMedical Engineering OnLine_ 45:9. DOI: [[10.1186/1475-925X-9-45|https://doi.org/10.1186/1475-925X-9-45]].  
<sup><a name="ref-4">[4]</a></sup>: Fang & Boas 2009 _Proceedings of the 2009 IEEE International Symposium on Biomedical Imaging_ 2009:1142. DOI: [[10.1109/ISBI.2009.5193259|https://doi.org/10.1109/ISBI.2009.5193259]].
