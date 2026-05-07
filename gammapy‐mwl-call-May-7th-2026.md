Notes:
10 participants 

Atreyee : has a student trying to plug Astrosat data as well 


Todo : 

- Discuss the infrastructure like Sonar cube. Do we need it ? 
Formatting is important. Let's wait for gammapy-main to have a new formatting scheme and reformat everything later.
Documentation and tutorials (could start from Mireia OP313 notebooks).

- what about the tests: which gammapy version will be tested.
- How do we distribute it and make release. Probably pip is simple enough.

- Which test data are necessary: missing Chandra so far. Only 1D spectral data so far. 

Current X-ray tools do not have specific tools designed for 3D generation of IRFs for example the exposure cube. You need to loop on position or energy slices.
One of the difficulty is that the PSF is not as easy as OGIP like ARF and RMF so there is not a single standard for every PSF in instruments.
The other issue is that the PSF is not symmetric outside the optical. CALDB can provide a PSF image but gammapy cannot have images for now.
This is also something that could be needed for Cherenkov telescopes (asymmetric PSF).
Being able to read PSF images in gammapy could be a first step.

- How should the gammapy ecosystem work alltogether. Main message for 

- Discuss open PR ?

- What is the mid-term/ long-term goal 

