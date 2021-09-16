# Overview
[get_SEDs.py](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/get_SEDs.py) contains a process that constructs a catalogue when no custom catalogue is provided. It does this by querying multiple catalogues (2MASS, SDSS, PanSTARRs, APASS, USNOB1) and identifying matches between 2MASS and each of the other catalogues. It will then select only one catalogue that matches with 2MASS using the priority ranking (SDSS > PanSTARRs > APASS > USNOB1). This catalogue will have all unavailable band's magnitudes modeled using model SEDs from [all_models.npy](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/all_models.npy). The modeling process finds the best fit modeled SED for all identified objects weighted by error. The modeled bands will then have their errors estimated using a reduced chi^2 metric and error functions from [err_dict.p](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/err_dict.p). Then the poorly modeled sources are cut and the catalogue is saved.

## Resources:
- [Flowcharts](#Flowcharts)
- [List of Method](#List-of-Methods)

# Flowcharts
### Functional Flowchart
Describes the order operations done in `get_SEDs.py`

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/get_SEDs_functional.png" alt="flowchart1"/>


### Structural Flowchart
Describes the internal structure of `get_SEDs.py` and the names of pertinent methods, classes, and files

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/get_SEDs_methods.png" alt="flowchart2"/>

# List of Methods
Provides brief description of each method called in chronological order

* [zeropoint](#zeropoint) - Initial method called from [zpoint](https://github.com/astroumd/photometrypipeline/wiki/Steps#zpoint) and [stack](https://github.com/astroumd/photometrypipeline/wiki/Steps#stack) steps. Calls/Receives catalogue info and sends catalogue to be saved.
* [find_field](#find_field) - Finds the best field to query catalogues based on initial extracted star coordinates.
* [catalogue](#catalogue) - Class that handles the creation of the catalogue.
   * [produce_catalogue](#produce_catalogue) - Constructs a catalogue by creating an instance of class `online_catalogue_query`, matching several catalogues to 2MASS, identifying which catalogue is best for each matched object, modeling bands that are not present in the catalogue.
* [online_catalogue_query](#online_catalogue_query) - Class that handles queries to remote catalogues.
   * [_query_all](#_query_all) - Queries all catalogues (2MASS, SDSS, PanSTARRs, APASS, USNOB1) on an independent thread.
   * [_query_2mass](#_query_2mass) - Queries 2MASS server.
   * [_parse_2mass](#_parse_2mass) - Parses 2MASS catalogue output. 
   * [_query_sdss](#_query_sdss) - Queries SDSS8 server.
   * [_parse_sdss](#_parse_sdss) - Parses SDSS catalogue output. 
   * [_query_panstarrs](#_query_panstarrs) - Queries Vizier server.
   * [_parse_panstarrs](#_parse_panstarrs) - Parses PanSTARRs catalogue output.
   * [_query_apass](#_query_apass) - Queries APASS server.
   * [_parse_apass](#_parse_apass) - Parses APASS catalogue output.
   * [_query_usnob1](#_query_usnob1) - Queries USNOB1 server.
   * [_parse_usnob1](#_parse_usnob1) - Parses USNOB1 catalogue output. 
* [fit_sources](#fit_sources) - Wrapper function for multiprocessor use when modeling missing bands, uses `all_models.npy`.
* [choose_model](#choose_model) - Finds best SED model for observed magnitudes and errors, uses `err_dict.p`.
* [_error_C](#_error_C) - Calculates weighted sum of squared errors.
* [all_models.npy](#all_models.npy) - File containing information for all SED models.
* [err_dict.p](#err_dict.p) - File containing information about modeled errors for each catalogue and band.
* [identify_matches](#identify_matches) - Uses 3d-Tree to match two lists of stars.
* [save_catalogue](#save_catalogue) - Save ASCII output for catalogue.

## zeropoint
**zeropoint**(input_file, band, output_file=None, usnob_thresh=15, alloptstars=False, quiet=False)
    
Calculate <band> zeropoint for stars in <input_file>.
Expects a space-or-tab-delimited ascii input file with the first column RA, the second DEC, and the third instrumental magnitude. Header/comments should be #-demarcated, and all non-commented rows in the file should be numbers only. If an output_file name is given, it saves the entire catalog to that file.
   
#### Params
* `input_file` **{array}**: Input RA, DEC, Magnitude as described above
* `band` **{str}**: Band of input file.
* `output_file` **{str, optional}**: Name of output file.
* `usnob_thresh` ***{int}***: The minimum number of APASS+SDSS sources required before starting to use USNOB sources
* `alloptstars` ***{bool}***:
* `quiet` ***{bool}***: If True, prints additional information.

