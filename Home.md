# **EPI distortion correction using a GRE B<sub>0</sub> field map**

## **1. Introduction**
On this page we explain how to use the gradient-echo field maps to perform distortion correction and registration of fMRI and structural images.

***


## **2. GRE B<sub>0</sub> field map preparation**
For the EPI distortion correction using a GRE B<sub>0</sub> field map, the first step would be to acquire some data with the Siemens _gre_field_mapping_ pulse sequence, and then prepare the B<sub>0</sub> field map using the available FSL tools. For a comprehensive description of the pipeline, as well as, the required protocol, please check out [here](https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/wiki).

***

## **3. Structural preparation**

T<sub>1</sub> weighted structural image needs to be brain extracted and segmented:

**Step 1:** Brain extract the T<sub>1</sub> weighted structural image by typing _bet_gui_ in the command line:

<img width="424" alt="image" src="https://github.com/Lin-Brain-Lab/EPI-distortion-correction-with-GRE-B0-field-map/assets/152513951/f51b2b84-ad5b-4f80-bda7-c2394c955f3d">


Load _T1.nii.gz_ and _T1_brain.nii.gz_ to FSLeyes to assess the performance, if desired.

**Step 2:**
We also need to segment the brain extracted T<sub>1</sub> weighted image as it is needed by the BBR registration in order to identify the desired boundaries (i.e. white matter boundaries):

    fast -B -I 10 -l 10 PATH/T1_brain.nii.gz

This will create several outputs in the PATH directory, of which the most important one for our purpose is the white matter partial volume estimate: _T1_brain_pve_2.nii.gz_. 

Load this, along the _T1_brain.nii.gz_ to FSLeyes to assess the performance:

<img width="1338" alt="image" src="https://github.com/Lin-Brain-Lab/EPI-distortion-correction-with-GRE-B0-field-map/assets/152513951/d7407043-ba2f-4881-8cf0-618d2f23e111">
 
**Step 3:** Make a binary segmentation from the white matter partial volume estimate _T1_brain_pve_2.nii.gz_:

    fslmaths PATH/T1_brain_pve_2.nii.gz -thr 0.5 -bin PATH/T1_wmseg.nii.gz

Where _-thr 0.5_ indicates that all voxels with more than 50% partial volume are selected as part of the binary mask. This can be used later on to assess the quality of the distortion correction.

***

## **4. BBR registration**
Now that the field map and the structural image are processed, we can apply the BBR registration of the fMRI (EPI) to the structural, using the field map information from section 2 to correct for geometric distortion.

Two EPI parameters are needed here:
1. Effective echo spacing: in our case 0.51ms
1. Phase encoding direction: blip down (i.e. AP or -y), or blip up (i.e. PA or y)

Place all the required data (as listed in the command line below) in the FSl directory, and run:

    epi_reg --echospacing=0.00051 --wmseg=T1_wmseg.nii.gz --fmap=FieldMap.nii.gz --fmapmag=Mag_e2.nii.gz --fmapmagbrain=Mag_e2_brain.nii.gz --pedir=-y  --epi=blip_down.nii.gz --t1=T1.nii.gz --t1brain=T1_brain.nii.gz --out=func2struct_negy

They main outputs can be viewed using FSLeyes:

1. _func2struct_negy.nii.gz:_ the functional image resampled into structural space, and distortion corrected
1. _func2struct_negy_fast_wmedge.nii.gz:_ binary image representing the white matter boundaries from the T<sub>1</sub> weighted structural image

***

## **5. in vivo example**

The EPI data were acquired on the Siemens 3T Prisma scanner from a healthy female volunteer using the EPI pulse sequence with the spatial resolution of 2.5 * 2.5 * 3 mm3, FOV = 210 * 210 mm2, matrix size = 64 * 64, rBW = 2230 Hz/Px, and echo spacing of 0.51ms. 


***

## **6. References**

1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
2. https://www.fmrib.ox.ac.uk/primers/intro_primer/ExBox19/IntroBox19.html