Goal for now is to get a gammapy-mwl standalone and OGIP reader in mwl (not main for now) :

* Katharina has PR for using only once the Sherpa wrapper when you have coumpounds models instead of one for each  

* Add eROSITA data 

* Check again `resample_energy_Edges` to see how it works. 

* Test an option for applying existing grouping on reading (1 and -1 generated elsewhere)

* Add a Tbabs 2d tabulated map (energy and Nh) so as to avoid to have to install xspec-models. Then people who need thermal apec models will need to install it.