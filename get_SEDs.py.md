# Overview
[get_SEDs.py](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/get_SEDs.py) contains a process that constructs a catalogue when no custom catalogue is provided. It does this by querying multiple catalogues (2MASS, SDSS, PanSTARRs, APASS, USNOB1) and identifying matches between 2MASS and each of the other catalogues. It will then select only one catalogue that matches with 2MASS using the priority ranking (SDSS > PanSTARRs > APASS > USNOB1). This catalogue will have all unavailable band's magnitudes modeled using model SEDs from [all_models.npy](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/all_models.npy). The modeling process finds the best fit modeled SED for all identified objects weighted by error. The modeled bands will then have their errors estimated using a reduced chi^2 metric and error functions from [err_dict.p](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/err_dict.p). Then the poorly modeled sources are cut and the catalogue is saved.

## Resources:
- [Flowcharts](#Flowcharts)
- [List of Functions](#List-of-Functions)

## Flowcharts
<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/get_SEDs_functional.png" alt="flowchart1"/>

## List of Functions
