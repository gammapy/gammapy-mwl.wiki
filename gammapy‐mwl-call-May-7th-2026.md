**Notes from the meeting:**
~10 participants 

Short introduction on who works on what.
Atreyee : has a student trying to plug Astrosat data as well. Would be great !


**General discussion :**

- Discuss the infrastructure like Sonar cube. Do we need it ? Maybe not now for gammapy-mwl.
Formatting is important but let's wait for gammapy-main to have a new formatting scheme and reformat everything later. As the codebase is small this should not be an issue.

- Documentation and tutorials (could start from Mireia OP313 notebooks).

- what about the tests: which gammapy version will be tested => we probably can focus on  gammapy 2.1 for now.
- How do we distribute it and make release. Probably pip is simple enough. No need for condo.

- Which test data are necessary: missing Chandra so far (could add Nustar and SVOM in the future). Only 1D spectral data so far.  We will not go for 3D analysis in v0.10

**About the 3D analysis :**
Current X-ray tools do not have specific tools designed for 3D generation of IRFs for example the exposure cube. You need to loop on position or energy slices.
One of the difficulty is that the PSF is not as easy as OGIP like ARF and RMF so there is not a single standard for every PSF in instruments.
The other issue is that the PSF is not symmetric outside the optical. CALDB can provide a PSF image but gammapy cannot have images for now.
This is also something that could be needed for Cherenkov telescopes (asymmetric PSF).
Being able to read PSF images in gammapy could be a first step.

- Tests: one issue for now is due to the Sherpa model which needs to be installed (GB large !).
 We could make test that only use sherpa models not Xspec models (that would require APEC for example). 
Will modify the pyproject file

- Provide a convenience function for the absorption. Wabs is analytical. Tbabs can be a template model (Mireias).

- Should a rebinning scheme included at least for the 1D.  Apply the external grouping from grppha. A convenience function would be nice as well. 
See the implementation in BSIXSA for X-rays here in pure python : https://github.com/renecotyfanboy/bsixsa/blob/a29c977f38803b6d6d9a94e2f3feba6b08e01e93/src/bsixsa/analysis/plotting.py#L333

- For the IXPE data, one would need to have Gaussian errors or systematic errors but you don't only need to have new statistics but also the container (the SpectrumDataset)
So maybe we don't need to include it in v0.10 

**- Discuss open PR :**

https://github.com/gammapy/gammapy-mwl/pull/25 
Problem was that the sherpa call breaks if you do model1+model2  (compound models) 
Alllows to do one call for multi-component model but hits a limit if parameters have similar names.  
Add tests
Add sherpa to the tests via a pytprojetct adding sherpa and gammapy 2.1 


https://github.com/gammapy/gammapy-mwl/pull/27
Discussion on which way is more efficient to produce the call to sherpa model but for now it was decided that we can probably stay with this option (which is the same one used for Naima models) and improve later if needed. If a solution is found to speedup Naima for plot_error then it can be adapted here as well.

**Roadmap to 0.1: **
Focus for now on count statistics column (not rates or handling systematics)
- Add Chandra + NuStar test datasets (+ Astrosat + SVOM later)
- Read data from multiple telescopes 
- Perform a simple fit even if it is a bad representation we just want the fit not to crash 
- Add tutorials to read and fit a few data with simple or more complex models.
 

**Action item**
- Add tests for eROSITA reading in test_ogip.py  => Katharina
- Add wabs absorption function +tests => Regis
- Add tabulated tbabs + tests  => Mireia
- Add sherpa back in the CI (but not xspec models) => Fabio
- Merge ongoing PRs => Fabio


