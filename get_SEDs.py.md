# Overview
[get_SEDs.py](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/get_SEDs.py) contains a process that constructs a catalogue when no custom catalogue is provided. It does this by querying multiple catalogues (2MASS, SDSS, PanSTARRs, APASS, USNOB1) and identifying matches between 2MASS and each of the other catalogues. It will then select only one catalogue that matches with 2MASS using the priority ranking (SDSS > PanSTARRs > APASS > USNOB1). This catalogue will have all unavailable band's magnitudes modeled using model SEDs from [all_models.npy](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/all_models.npy). The modeling process finds the best fit modeled SED for all identified objects weighted by error. The modeled bands will then have their errors estimated using a reduced chi^2 metric and error functions from [err_dict.p](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/err_dict.p). Then the poorly modeled sources are cut and the catalogue is saved.

## Resources:
- [Flowcharts](#Flowcharts)
- [List of Method](#List-of-Methods)

## Flowcharts
### Functional Flowchart
Describes the order operations done in `get_SEDs.py`

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/get_SEDs_functional.png" alt="flowchart1"/>


### Structural Flowchart
Describes the internal structure of `get_SEDs.py` and the names of pertinent methods, classes, and files

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/get_SEDs_methods.png" alt="flowchart2"/>

## List of Methods
Provides brief description of each method called in chronological order

