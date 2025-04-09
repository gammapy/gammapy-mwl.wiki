# Notes from the meeting

Two different use cases 1D or 3D 
The 1D case is probably easier 
REading event list (DL3) is harder and more instrument specific than reading DL4
OGIP Reader could be improved in main gammapy 
Linear or log binning when reading 

For the modeling, we rely on the Sherpa Xspec models gammapy wrapper.

Possible team members : Katharina, Mireia, Fabio, Régis, anyone interested  

### Actions :   
* Organize a kick-off meeting to setup  dedicated meeting separate from gammapy-dev 
* Setup the repository : CI , devops, setup, have good docstring, tests on reader, and a way to distribute it via pypi + doi
* Gather 1D spectra from different telescopes (Chandra, XMM, eROSITA, Swift XRT, NuSTAR) with reference origin & license
* Would be good to have an OFF spectra with different livetime to check and GROUPING and QUALITY columns
* Add code from gammapyXray & some code from Katharina (edisp kernel TLMIN keyword) ?
* Make tests 
* List what needs to go into the New Xray-OGIP reader 1D to make it compatible with the test datasets
* Test the Read the GROUPING column and create a new Dataset and have an option to apply grouping or not
* Columns : GROUPING, QUALITY (safe_mask) lower priority STAT_ERR (not equiv.), SYST_ERR (not equiv. or maybe the weights)
* keywords : Area scale, backscale (ratio of on/off backscale is ~ the alpha) 
* Define the current scope in the README and say what we can do or not do.  The main goal is to bring X-ray data into gammapy Datasets not be a drop-in replacement for Xspec


### Questions :  
* How to handle the different livetime btw ON, OFF. Gammapy datasets have only one exposure time.
* What about columns as GROUPING (or count rate and STAT_ERR column). Currently gammapy-xray regroups to match the groups
* Is there a rebinning functions with min number of counts => yes 

