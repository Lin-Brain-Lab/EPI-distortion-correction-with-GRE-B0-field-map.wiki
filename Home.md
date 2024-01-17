# **EPI distortion correction using a GRE B<sub>0</sub> field map**

## **1. Introduction**


***


## **2. GRE B<sub>0</sub> field map preparation**
The first step would be to acquire required data with the Siemens _gre_field_mapping_ pulse sequence, then and prepare the B<sub>0</sub> field map using available FSL tools. For a comprehensive pipeline description, please refer to https://github.com/Lin-Brain-Lab/GRE-B0-field-mapping-for-Siemens-3T-Prisma-scanner/wiki .


***

## **3. Structural preparation**


***

## **4. BBR registration**


***

## **5. in vivo example**

The required data were acquired using the EPI pulse sequence with the spatial resolution of 2.5 * 2.5 * 3 mm3, FOV = 210 * 210 mm2, matrix size = 64 * 64, rBW = 2230 Hz/Px, and echo spacing of 0.51ms. 

Sample in vivo axial brain slices from a healthy female volunteer acquired on a Siemens 3T Prisma, as well as, the corresponding distortion corrected slices are presented for demonstration:

***

## **6. References**

1. https://fsl.fmrib.ox.ac.uk/fsl/fslwiki/FUGUE/Guide
2. https://www.fmrib.ox.ac.uk/primers/intro_primer/ExBox19/IntroBox19.html