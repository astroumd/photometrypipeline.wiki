## Steps (photometry\reduction\steps\)
* [prepare.py](#prepare)       - Normalize header keywords and subtract master bias and dark frames.
* [flatten.py](#flatten)       - Divides by master flat.
* [makesky.py](#makesky)       - Creates sigma clipped median master sky flat.
* [skysub.py](#skysub)         - Subtracts master sky and median of sky.
* [crclean.py](#crclean)       - Removes cosmic rays
* [astrometry.py](#astrometry) - Fixes WCS coordinates.
* [zpoint.py](#zpoint)         - Calculates zero point and flux scale.
* [stack.py](#stack)           - Stacks frames using Swarp.

## Prepare
Prepares the data by converting the multi-header extension FITS files
to a standard single frame, adding extra information to the header, and removing extraneous headers. Creates a binary image containing detailing the saturated pixels for each frame. Then preforms bias and dark subtraction via master bias and master dark files.

***In:*** raw object files in selected folder (`*.fits`), master bias (`bias_*.fits`) , (if applicable) master dark (`dark_*.fits`).

***Out:*** bias and dark subtracted frames (`p*.fits`), binary saturation image (`SAT_*.fits`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/flowchart_prepare.py.png
" alt="flow_prepare"/>

### Functions
#### Called Externally
* autopipedefaults - Set commonly used variables to use throughout each step.
* autopipeprepare - Detects master bias/dark and runs `pipeprepare` on valid frames, assigns 'p' prefix.
#### Called Internally
* [pipeprepare](#pipeprepare) - Normalize header keywords in FITS files and performs bias/dark subtraction.
* [find_sats](#find_sats) - Creates a binary image detailing saturated pixels.


## Flatten
Flattens the data by dividing each image by the flatfield (master flat).  A more
refined cropping is also done at this stage, depending on the placement
of the image area during the run (which is variable.)

***In:***  Bias/dark subtracted frames (`p*.fits`), master flat (`flat_*.fits`).

***Out:*** Flattened frames (`fp*.fits`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/flowchart_flatten.png" alt="flow_flatten"/>

### Functions
#### Called Externally
* autopipeimflatten - Detects master flat, calls `flatpipeproc`, appends 'f' prefix.
#### Called Internally
* [flatpipeproc](#flatpipeproc) - Check if flat is same size as data, then divide for correct filter.


## Makesky
Makes a master sky for each filter to be used for sky subtraction. If `skyflattarg == True` then will construct a master sky for each target/filter combination. A master sky is created by first making a 3D stack of images with the same filter or filter/target. Then it identifies which pixels are considered source pixels and excludes them. Then it take the sigma clipped median pixel by pixel across the stack of images. Any overlapping source pixels across all images are interpolated over.

***Note: Master sky keywords are taken from the middle image of the stack of images. Many keywords will not be useful.***

***In:***  Flattened frames (`fp*.fits`).

***Out:*** Master sky (eg. `sky-Z.fits` or `sky-Z_GRB180618A.fits`), (if `debug == True`) a binary plot detailing which pixels are being masked (`sky-*skymask.fits`) 

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/Flowchart_Makesky.png" alt="flow_makesky"/>

### Functions
#### Called Externally
* autopipemakesky - Creates a stack of images by filter or by unique filter/target combinations, calls `call_skypipecombine`.
#### Called Internally
* [call_skypipecombine](#call_skycombine) - 
* [skypipecombine](#skycombine) - Create sigma clipped median sky flat.
* [medclip](#medclip) - Median iterative sigma-clipping.
* [medclip2d](#medclip2d) - Median iterative sigma-clipping over 2d array.
* [masked_interpolation](#masked_interpolation) - Interpolates over masked locations.

## Skysub
Subtracts out master sky and median if `mastersky == True`, or else subtracts only the median. If `skyflattarg == True` will search for master sky of the form `sky-FILTER_TARGNAME.fits`, or else of the form `sky-FILTER.fits`.

***In:***  Flattened frames (`fp*.fits`), Master sky (eg. `sky-Z.fits` or `sky-Z_GRB180618A.fits`).

***Out:*** Sky subtracted frames (`sfp*.fits`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/Flowchart_skysub.png" alt="flow_skysub"/>

### Functions
#### Called Externally
* autopipeskysubmed - Subtracts median, does not use master sky, appends 's' prefix.
* autopipeskysub - Locates appropriate master sky file, calls `skypipeproc`,  appends 's' prefix.
#### Called Internally
* [skypipeproc](#skypipeproc) - Subtracts master sky flat from data, then subtracts median of that from remaining data.


## Crclean
Removes cosmic rays using the independent routines [cosmics.py](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/cosmics.py) that use Laplacian cosmic ray identification. This process can be skipped with `nocrclean = True` in [autoproc](https://github.com/astroumd/photometrypipeline/wiki/autoproc.py)  

 *This can be a time-consuming process*. 

***In:***  Sky subtracted frames (`sfp*.fits`)

***Out:*** Cosmic ray removed frames (`zsfp*.fits`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/Flowchart_crclean.png" alt="flow_crclean"/>

### Functions
#### Called Externally
* autopipecrcleanim - Calls `cosmiczap`, appends 'z' prefix.
#### Called Internally
* [cosmiczap](#cosmiczap) - Remove cosmic rays using Laplacian cosmic ray identification written in `cosmics.py`.

## Astrometry
Solves the astrometry of the field against the best available online catalog
(SDSS/2MASS/PanSTARRs/APASS/USNO-B1.0), using the independent [vlt_autoastrometry.py](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/astrom/vlt_autoastrometry.py) code.
(Also requires `sextractor` to be installed.) 

Uses two passes of `Scamp` for a 
secondary correction.  Scamp accounts for distortion.  Uses higher distortion
parameters if already supplied distortion keywords.

***In:***  Cosmic ray zapped frames (`zsfp*.fits`)

***Out:*** Astrometry corrected frames (`azsfp*.fits`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/Flowchart_astrometry.png" alt="flow_astrometry"/>

### Functions
#### Called Externally
* autopipeastrometry - Calls [vlt_autoastrometry.py](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/astrom/vlt_autoastrometry.py) for initial coordinate correction, calls `astrometry` twice for coordinate refinements, appends 'a' prefix.
#### Called Internally
* [astrometry](#astrometry) - Run `sextractor` and `scamp` to refine astrometric solution.

## Zpoint
Calculates zero point and flux scale for each field to be used in stacking via a weighted masked median. It first finds sources via `sextractor`. Then it constructs a catalogue based off of a either a passed in custom catalogue (`customcat`) or creates a catalogue using [get_SEDs.py](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/photometry/dependencies/get_SEDs.py). It identifies and matches the extracted sources and the catalogue sources. Then it removes sources containing saturated pixels using `SAT_*.fits` files. Then it calculates the zero point using a robust scatter method. Then it calculates the flux scale and removes frames with a bad zero point or flux scale. This step heavily utilizes methods from [autoproc_depend.py](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py).

***In:***  Astrometry corrected frames (`azsfp*.fits`), binary saturation image (`SAT_*.fits`).

***Out:*** Zero point calibrated frames (`tazsfp*.fits`), Coordinates of saturated sources (SATcoords_*.txt), (if `debug == True`) a plot of difference between catalogue and observed magnitudes before/after zero point calculation ('zptall_*.png'/`zpt_*.png`) and a histogram of magnitude errors for all observed sources (`zptall_hist_*.png`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/flowchart_zpoint.png" alt="flow_zpoint"/>

### Functions
#### Called Externally
* autopipezpoint - Extracts sources via `autoproc_depend/findsexobj`, creates catalogue using `get_SEDs.py`, identifies matches between extracted sources and catalogue via `autoproc_depend/identify_matches`, removes saturated sources, calculates zeropoint using `autoproc_depend/calc_zpt`, calculates flux scale, removes bad frames, appends 't' prefix.
#### Called Internally
* [autoproc_depend/findsexobj](#findsexobj) - Find `sextractor` objects with optional inputs. Estimates seeing from stars found.
* [autoproc_depend/calc_zpt](#calc_zpt) - Find zeropoint using robust scatter.
* [autoproc_depend/robust_scat](#robust_scat) - Calculate robust scatter and set the weight of those above this limit to 0.
* [autoproc_depend/identify_matches](#identify_matches) - Use a kd-tree (3d) to match two lists of stars, using full spherical coordinate distances.

## Stack
Uses flux scale to stack images using `Swarp`. Extracts sources via `autoproc_depend/findsexobj`, creates catalogue using `get_SEDs.py`, identifies matches between extracted sources and catalogue via `autoproc_depend/identify_matches`, reads coordinates of saturated sources from SATcoords_*.txt and removes those sources, calculates the absolute zeropoint using `autoproc_depend/calc_zpt`. Saves coadded images.

***In:***  Zero point calibrated frames (`tazsfp*.fits`), Coordinates of saturated sources (SATcoords_*.txt).

***Out:***  Coadded images (`coadd[object].[filter].fits`), (if `debug == True`) a plot of difference between catalogue and observed magnitudes before/after zero point calculation ('zptall_COADD_*.png'/`zpt_COADD_*.png`) and a histogram of magnitude errors for all observed sources (`zptall_hist_COADD_*.png`).

<img src="https://github.com/astroumd/photometrypipeline/blob/master/wiki_files/Flowchart_stack.png" alt="flow_stack"/>

### Functions
#### Called Externally
* autopipestack - Uses flux scale to stack images in `Swarp`, calculates absolute zero point correction, and save Coadded images.
#### Called Internally
* [autoproc_depend/findsexobj](#findsexobj) - Find `sextractor` objects with optional inputs. Estimates seeing from stars found.
* [autoproc_depend/calc_zpt](#calc_zpt) - Find zeropoint using robust scatter.
* [autoproc_depend/robust_scat](#robust_scat) - Calculate robust scatter and set the weight of those above this limit to 0.
* [autoproc_depend/identify_matches](#identify_matches) - Use a kd-tree (3d) to match two lists of stars, using full spherical coordinate distances.

# All Functions

## pipeprepare
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L12 "Source") **pipeprepare**(<i>filename, [outname=None, biasfile=None, darkfile=None, verbose=1]</i>)

Adds additional header keywords needed later on in the pipeline and removes unnecessary header keywords by looking through a list of mandatory keywords. Also runs bias and dark subtraction for filters with an existing master bias/dark (CCDs). The prepared images are written to disk with `outname`.

#### Params

* `filename` **{str or list of str}**: Absolute path to FITS file, or list of paths, or file w/list of paths.
* `outname` **{str, optional}**: Specify output file to write to disk.
* `biasfile` **{str, optional}**: Absolute path to bias file.
* `darkfile` **{str, optional}**: Absolute path to dark file.
* `verbose` **{bool, optional}**: Print out comments.

## find_sats
**find_sats**(filename, data, header)

Uses 'SATURATE' keyword to determine which pixels in the original image are saturated. Creates/saves a binary image of saturated pixels (0: saturated, 1: unsaturated).

#### Params

* `filename` **{str}**: Absolute path to FITS file.
* `data` **{list}**: Data array from FITS file.
* `header` **{list}**: Header information form FITS file

## flatpipeproc
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L131 "Source") **flatpipeproc**(<i>filename, flatname, [flatminval=0, flatmaxval=0]</i>)

Checks if flat is same size as data, then divides for correct filter.

#### Params

* `filename` **{str or list of str}**: Absolute path to FITS file, or array of paths, or file w/list of paths.
* `flatname` **{str}**: Absolute path to FITS master flat file.
* `flatminval` **{float, optional}**: If not set to 0 below this value will set to NaNs.
* `flatmaxval` **{float, optional}**: If not set to 0 below this value will set to NaNs.

## skypipecombine
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L220 "Source") **skypipecombine**(<i>filelist, outfile, filt, pipevar, [removeobjects=None, objthresh=6, algorithm='median', trimlo=None, trimhi=None, mincounts=1, maxcounts=55000, satlevel=30000, type=None]</i>)

Create sigma clipped median sky flat. Scales each file based on the overall sigma clipped median, then removes objects selected with `sextractor` (uses flux fraction radius) in each file. Removes saturated pixels. Calculates sigma clipped median of each pixel and saves anything with non-finite values (saturated or source) to the median of the entire frame.  Save with `outfile` name.

#### Params

* `filename` **{str or list of str}**: Absolute path to FITS file, or list of paths, or file w/list of paths.
* `outfile` **{str}**: Name for output fits file.
* `filt` **{str}**: Absolute path to filter file.
* `pipevar` **{dict}**: (Input pipeline parameters)[https://github.com/astroumd/photometrypipeline/wiki/autoproc_steps.py#pipeline-input-parameters].
* `removeobjects` **{bool, optional}**: Specifies if objects should be removed.
* `objthresh` **{float, optional}**: Sets sigma in [removeobjects](#removeobjects) (default is 6).
* `algorithm` **{str, optional}**: Algorithm to solve (mean or median, default is `median`).
* `trimlo` **{bool, optional}**: Trim off bottom of data in mean algorithm mode (default is 25%).
* `trimhi` **{bool, optional}**: Trim off top of data in mean algorithm mode (default is 25%).
* `mincounts` **{int, optional}**: Sets minimum counts allowed (default is 1).
* `maxcounts` **{int, optional}**: Sets minimum counts allowed (default is 55000).
* `satlevel` **{int, optional}**: Sets saturation level (default is 30000).
* `type` **{str, optional}**: Sets `SKYTYPE` keyword in header of `outfile` to this string.

#### Dependencies
[medclip](#medclip), `sextractor`.

#### Example & Usage
See autoproc_steps.py at [line 277](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L277).

```python
skypipecombine( files[skyflats], 
                outflatname, 
                file,
                pipevar, 
                removeobjects=True, 
                type='sky' )
```

## skypipeproc
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L428 "Source") **skypipeproc**(<i>filename, flatname, outfile, [flatminval=None, flatmaxval=None]</i>)

Subtracts sky flat from data and then subtracts median of that from remaining data. 

#### Params

* `filename` **{str or list of str}**: Absolute path to FITS file, or list of paths to be sky subtracted.
* `flatname` **{str}**: Absolute path to sky flat FITS file.
* `outfile` **{str}**: Name for output fits file.
* `flatminval` **{float, optional}**: Minimum required value in flat (default for `SKYCTS` calculation is 0.1).
* `flatmaxval` **{float, optional}**: Maximum required value in flat.

## cosmiczap
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L534 "Source") **cosmiczap**(<i>filename, outname, [sigclip=6.0, maxiter=3, verbose=True]</i>)

Removes cosmic rays using Laplacian cosmic ray identification written in [cosmics.py](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/cosmics.py).  

#### Params

* `filename` **{str or list of str}**: Absolute path to FITS file, or list of paths to be cosmic ray zapped.
* `outfile` **{str}**: Name for output fits file.
* `sigclip` **{float, optional}**: Sigma to clip.
* `maxiter` **{int, optional}**: Maximum number of times to iterate loop.
* `verbose` **{bool, optional}**: Print out comments.

#### Example & Usage
See autoproc_steps.py at [line 484](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L484).

```python
cosmiczap( file, 
           outfile, 
           sigclip=6.0, 
           maxiter=1, 
           verbose=pipevar['verbose'] )
```

## astrometry
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L573 "Source") **astrometry**(<i>atfimages, [scamprun=1, pipevar=None]</i>)

Run `sextractor` and `scamp` to refine astrometric solution.  

#### Params

* `atfimages` **{list of str}**: List of absolute paths of images to run through `scamp`.
* `scamprun` **{int, optional}**: The first run does a LOOSE run with distortion degree 1, any other run will look for high distortion parameters, if it finds it will use distortion degree 7, otherwise 3 (will also cut out `FLXSCALE` on runs after 1).
* `pipevar` **{dict}**: (Input pipeline parameters)[https://github.com/astroumd/photometrypipeline/wiki/autoproc_steps.py#pipeline-input-parameters].

#### Example & Usage
See autoproc_steps.py at [line 619](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L619) and [line 622](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L622).

## findsexobj
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L673 "Source") **findsexobj**(<i>file, sigma, pipevar, [masksfx=None, zeropt=25.0, maptype='MAP_WEIGHT', wtimage=None, fwhm=1.5, pix=0.3787, aperture=5.0, elong_cut=1.5, quite=0]</i>)

Finds `sextractor` objects with optional inputs. Estimates seeing from stars found.   

#### Params

* `file` **{str}**: Absolute path to FITS file to run `sextractor` on.
* `sigma` **{float}**: Detection threshold and analysis threshold for `sextractor`.
* `pipevar` **{dict}**: (Input pipeline parameters)[https://github.com/astroumd/photometrypipeline/wiki/autoproc_steps.py#pipeline-input-parameters].
* `masksfx` **{str, optional}**: Identifier for `sextractor` `CHECKIMAGE_NAME`.
* `zeropt` **{float, optional}**: Input value for `sextractor` `MAG_ZEROPOINT`.
* `wtimage` **{str, optional}**: Absolute file for input for `sextractor` `WEIGHT_IMAGE`.
* `fwhm` **{float, optional}**: Input value for `sextractor` `SEEING_FWHM`.
* `pix` **{float, optional}**: Input value for `sextractor` `PIXEL_SCALE`.
* `aperture` **{float, optional}**: Input value for `sextractor` `PHOT_APERTURES`.
* `elong_cut` **{float, optional}**: Cutoff limit for `FWHM` calculation of elongation to eliminate non-stars.
* `quiet` **{bool, optional}**: Disable output from `sextractor`.

#### Example & Usage
See autoproc_steps.py (`autopipestack`) at [line 745](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L745), [line 935](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L935) and  [line 944](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L944).

## calc_zpt
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L785 "Source") **calc_zpt**(<i>catmag, obsmag, wts, [sigma=3.0, plotter=None]</i>)

Find zeropoint using robust scatter.  

#### Params

* `catmag` **{list}**: 2d array with catalog magnitudes `catmag[nobs,nstar]`.
* `obsmag` **{list}**: 2d array with catalog magnitudes `obsmag[nobs,nstar]`.
* `wts` **{list}**: 2d array with weights `wts[nobs,nstar]`.
* `sigma` **{float, optional}**: Sigma value for how far values can be from robust scatter value.
* `plotter` **{str, optional}**: Absolute path to save zeropoint plot.

#### Output
* `z2` - Zeropoint correction.
* `scats` - Robust scatter of each observation.
* `rmss` - Standard deviation (without bad weight points) of each observation.

#### Example & Usage
See autoproc_steps.py (`autopipestack`) at [line 844](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L844), and [line 1039](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L1039).

## robust_scat
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L856 "Source") **robust_scat**(<i>diff, wts, nobs, nstars, sigma</i>)

Calculate robust scatter and set the weight of those above this limit to 0.  

#### Params

* `diff` **{list}**: Values to calculate robust scatter over.
* `wts` **{list}**: Weights (0 is bad).
* `nobs` **{int}**: Number of observations to iterate over.
* `nstars` **{int, optional}**: Number of stars to iterate over.
* `sigma` **{float, optional}**: Sigma*robust scatter that is acceptable.

#### Output
* `scats` - robust scatter of each observation.
* `rmss` - standard deviation (without bad weight points) of each observation.

#### Example & Usage
See autoproc_depend.py (`calc_zpt`) at [line 829](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L829).

## medclip
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L892 "Source") **medclip**(<i>indata, [clipsig=3.0, maxiter=5, verbose=0]</i>)

Median iterative sigma-clipping.

#### Params

* `indata` **{list}**:  Array to be clipped.
* `clipsig` **{float, optional}**: Sigma to clip around.
* `maxiter` **{int, optional}**: Maximum number of times to clip.
* `verbose` **{bool, optional}**: Print out comments.

#### Example & Usage
See autoproc_depend.py (`skypipecombine`) at [line 305](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L305), [line 352](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L352).

## medclip2d
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L892 "Source") **medclip**(<i>indata, [clipsig=3.0, maxiter=5, verbose=0, overaxis=0]</i>)

Median iterative sigma-clipping.

#### Params

* `indata` **{list}**:  Array to be clipped.
* `clipsig` **{float, optional}**: Sigma to clip around.
* `maxiter` **{int, optional}**: Maximum number of times to clip.
* `verbose` **{bool, optional}**: Print out comments.
* `overaxis` **{int, optional}**: Axis that we want to take median over.

#### Example & Usage
See autoproc_depend.py (`skypipecombine`) at [line 377](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L377).

## identify_matches
[<>](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_depend.py#L990 "Source") **identify_matches**(<i>queried_stars, found_stars, [match_radius=3.0]</i>)

Use a kd-tree (3d) to match two lists of stars, using full spherical coordinate distances.

#### Params

* `queried_stars` **{list}**: Numpy arrays of `[ [ra,dec],[ra,dec], ... ]` (all in decimal degrees).
* `found_stars` **{list}**: Numpy arrays of `[ [ra,dec],[ra,dec], ... ]` (all in decimal degrees).
* `match_radius` **{float, optional}**: Max distance (in arcseconds) allowed to identify a match between two stars.

#### Example & Usage
See autoproc_steps.py (`autopipestack`) at [line 790](https://github.com/astroumd/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L790), and [line 988](https://github.com/maxperry/photometrypipeline/blob/master/photopipe/reduction/auto/autoproc_steps.py#L988).




## TODO:
def masked_interpolation(image, method='nearest'):
    """
    Interpolates over masked locations
    Parameters
    ----------

    image : np.array
    method : ‘linear’, ‘nearest’, ‘cubic’}, optional

    Returns np.array
    -------
    """