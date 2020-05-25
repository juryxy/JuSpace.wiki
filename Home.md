# Welcome to the JuSpace wiki!

JuSpace is a Matlab based toolbox allowing for spatial correlation of various imaging modalities (i.e. functional and resting state fMRI derived maps) with positron emission tomography derived receptor patterns.

JuSpace userface is started by calling JuSpace in the Matlab command window.
![](https://github.com/juryxy/JuSpace/blob/master/Figure1_JuSpace.png)

# Workflow

The analysis workflow starts with the user selecting imaging data to correlate with provided PET maps. Either data for a single modality (files 1 only) or data to generate a contrast between conditions (files 1 and files 2, i.e. patients vs. healthy controls or pre- vs. post-treatment data). The pre-selected atlas is the neuromorphometrics atlas included in SPM12 excluding white matter and cerebrospinal fluid regions (Friston et al., 1994). The atlas probability tissue labels were derived from the ``MICCAI 2012 Grand Challenge and Workshop on Multi-Atlas Labeling'' (https://masi.vuse.vanderbilt.edu/workshop2012/index.php/Challenge_Details).  The atlas can be changed to any custom atlas using the “Select atlas” button.  Next, the computing option is selected. Currently available options are: 


(1) Effect size between groups (computes Cohen’s d for each atlas region between groups)

(2) Effect size of pair-wise differences (computes Cohen’s d for pair-wise differences between files in files 1 relative to files 2

(3) Mean from files 1 (computes mean value per atlas region for files 1)

(4) Files 1 each image (extracts mean value per atlas region for each file from files 1)

(5) Compute individual z-score maps for each file in files 1 relative to files 2

(6) Computes pair-wise differences between files 1 and files 2

(7) Computes leave-one-out z-scores maps for each file in files 1 relative to other files in files 1

(8) Files 1 each image (extracts mean value per atlas region for each file from files 1) and tests the obtained correlation distribution from all files against null distribution


Further, the analysis type is selected (Pearson correlation, Spearman correlation or multiple linear regression). PET maps can be selected by clicking on the respective name (multiple selection option is supported, i.e. hold control button during selection on a Windows machine). The currently available PET receptor maps are listed in Table 1. The saving directory has to be specified using the “Save directory” button. The “Compute” button initiates the computation by calling the function “compute_DomainGauges” with the above parameters.

Please cite the respective sources (s. source information document included with the toolbox) if you use any of the provided PET and SPECT maps.
