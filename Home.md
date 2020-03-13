Welcome to the JuSpace wiki!

JuSpace is a Matlab based toolbox allowing for spatial correlation of various imaging modalities (i.e. functional and resting state fMRI derived maps) with positron emission tomography derived receptor patterns.

JuSpace userface is started by calling JuSpace in the Matlab command window.
![](https://github.com/juryxy/JuSpace/blob/master/Figure1_JuSpace.png)

Workflow

The analysis workflow starts with the user selecting imaging data to correlate with provided PET maps. Either data for a single modality (List group 1 only) or data to generate a contrast between conditions (list 1 and list 2, i.e. patients and healthy controls or pre- and post-treatment data). The pre-selected atlas is based on the neuromorphometrics atlas included in SPM12 excluding white matter and cerebrospinal fluid regions. The atlas can be changed to any custom atlas using the Select atlas button.  Next, the computing option is selected. Currently available options are: 

(1) Effect size between groups (computes Cohen’s d for each atlas region between groups)

(2) Effect size of pair-wise differences (computes Cohen’s d for pair-wise differences between files in list 1 relative to list 2

(3) Mean from list 1 (computes mean value per atlas region for list 1)

(4) List 1 each image (extracts mean value per atlas region for each file from list 1)

(5) Compute individual z-score maps for each file in list 1 relative to list 2

(6) Computes pair-wise differences between list 1 and list 2

(7) Computes leave-one-out z-scores maps for each file in list 1 relative to other files in list 1


Further, the analysis type is selected: Pearson correlation, Spearman correlation or multiple linear regression. 
PET maps can be selected by clicking on the respective name (multiple selection option is supported, i.e. hold control button during selection on a Windows machine). 
The saving directory has to be specified using the “Save directory” button. 
The “Compute” button initiates the computation by calling the function “compute_DomainGauges” with the above parameters.
