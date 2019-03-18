## Core Instructions

**Core**

- Measure fluxes: _general reccomendations_
    - All images should be corrected by the primary beam of the telescope of their original observation, except for:
		- _Primary beam correction_
			- `pbcorrM.py inIm.fits telescope`
			- **to finish to automatize**
    	- Mosaiced images (the correction is done at the moment of deconvolution)
    	- VLA images ?
    - The flux density of an extended image corresponds to the sum of the flux in **JY/beam** of each pixel in the source **_multiplied_** by the **beamArea/pixArea**
    - The flux density of a point source is equal to the peak flux within the source.

- Regridding and convolution: _general reccomendations_
	- In an extended source, the spectral shape of the radio emission must be conserved per pixel.
	- Maps must be converted from **JY/beam** to **Jy** and regridded/convolved and then converted to **Jy/Beam** again.
	- Procedure done with `synage++`: `convl.script` 
	- We convolve only the central part of the _MeerKAT_ observations and convert to 32BIT for `synage++`
		- `makeMask.py -cutCtr -px 100 -py 100 -f <name-of-file>`
		- `makeMask.py -cv32 -f <name-of-file>`

- Measure fluxes: _practicalities_
	- Script: `core-fluxes.ipynb`
	- Fluxes of 3 components
		- Total within `ds9` region; `label=Tot`
		- Core = peak; `label=Beam`
		- Jets = Total - peak; `label=Out`
	- 4 different measurements `aut = Orig, ALall, Syn`
		- `AlAll` indicates the dataset with my datareduction of the ALMA observations.
	1. Fluxes are first measured on the original images, i.e. the images corrected by the primary beam (except ACA, see above).
		- **fluxInt** option: 'None'
		- In : `coreFileNamesOrig.tbl`
		- Out : `coreFlux+label+Orig.tbl`
		- OutSyn: `synageFlux+label+Orig.tbl` 		
	2. Considering the ALMA image reduced by me.
		- In : `coreFileNamesALall.tbl`		
		- Out : `coreFlux+label+ALall.tbl`
		- OutSyn: `synageFlux+label+ALall.tbl`
	3. Using `synage++`, images are regridded to the _MeerKAT_ image, then convolved to the worst resolution (, $x(\mathrm ACA), y(\mathrm MeerKAT)$)
		- **fluxInt** option: 'CvRg'
		- In : `coreFileNamesSyn.tbl`	
		- Out : `coreFlux+label+Syn.tbl`
		- OutSyn: `synageFlux+label+Syn.tbl` 
- Global SED analysis: _reminder_
	-`synage++` instructions & scripts
		- scripts: `synCore+label+aut.script`
		- In: from `synIn` run for each combination of _label_ (`Beam`,`Out`) and _aut_(`Orig`,`ALall`,`Syn`)
		- OutSyn: `core+label+aut+CI.stats`, `core+label+aut+CIOFF.stats` ,`core+label+aut+CI_point1_fit.dat`, `core+label+aut+CIOFF_point1_fit.dat`
	- Plots: `core-SED-plots.ipynb`
		- In: OutSyn + OutTable
		- Out: 
			- flux densities of core and jets `coreJets+aut+.png`
			- flux denisites overlaid with CI, CIOFF model `coreJetsMod+aut+.png`
			- flux density and model overlay for single component: `coreMod+aut+.png`, `jetsMod+aut+.png`
		- Comments on `aut=Orig` : the ALMA data seems to be offset
		- Comments on `aut= ALall`: the ALMA data shows the correct fluxes -> **synage analyis is performed including this dataset**
		- Comments on `aut=Syn`: the SED corresponds to the one measured on the original datasets
- SED maps: _procedure_
	- all images are regridded to the reference frame of the 1030MHz image (cut in the innermost 100 pixels).
	- all images are convolved to the common resolution of $\Theta_x = 18.5'' ,\,\, \Theta_y = 9''$
	- IN : `synMaps.script` + `synageMapsFileNames.def` + `CONVL/MASK.fits` (mask built on 1030MHz convolved image, cutoff = 0.0025, `makeMask.py -m -f <name-of-file> -c 0.0025`)
	- **Option 1**: free injecion index + free break frequency
	- OUT-1
	- **Option 2**: injection index fixed to the one of the lobes 
	- OUT-2
- Continuum plots
	- Script: `core-cont-plots.ipynb`
	- 4 panels with the analysed observations (1.4, 4.6, 15 and 108 GHz)