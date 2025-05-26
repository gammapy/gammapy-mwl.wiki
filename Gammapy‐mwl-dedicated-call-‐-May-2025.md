# Meeting notes

Most of the technical architecture (same as the gammapy one) is in place.
This allows to : 
- running tests using TOX 
Tox.ini is where you describe the pipelines for CI   

- Build Sphinx documentation architecture (when needed, not high priority now)


# Todo list :

- Adding test data in a directory in root directory add RMF (could rely on HEACIT later on)
- Add gammapyXray from Mireia code in separate modules
- Then test our own codes using the gammapy-mwl code
- Open issues and PR to fix issues

Things discussed : 
- Grouping : see the existing implementation gammapy `resample_energy_Edges` but needs improvments 
Best option would be to resample and have `E_reco` being rebinned (`E_true` is still on original size)

- Question of Sherpa model when reading a complex model : multiple calls or one larger expression

- FutureWarning in ciao to be fixed ` FutureWarning: calc() requires pars,lo,hi arguments, sent 2 arguments`