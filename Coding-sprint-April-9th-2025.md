# Notes from the meeting

Two different use cases 1D or 3D 
The 1D case is probably easier 
REading event list (DL3) is harder and more instrument specific than reading DL4
OGIP Reader could be improved in main gammapy 
Linear or log binning when reading 

Make test datasets of 1 spectra and event list from different instruments 
and test OGIP reader on this ?

### Actions :   
* Gather 1D spectra from different telescopes (Chandra, XMM, eROSITA, Swift XRT, NuSTAR)
* List what needs to go into the New Xray-OGIP reader 1D to make it compatible with the test datasets
* Test the Read the GROUPING column and create a new Dataset and have an option to apply grouping or not

### Questions :  
* What about columns as GROUPING (or count rate and STAT_ERR column). Currently gammapy-xray regroups to match the groups
* Is there a rebinning functions with min number of counts => yes 

