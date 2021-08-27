Below is a list of all functions that are part of the reduction module, grouped by filename.

## Preprocess
* [preproc.py](https://github.com/astroumd/photometrypipeline/wiki/preproc.py) -  **preprocessing functions**.
  * [choose_calib](https://github.com/astroumd/photometrypipeline/wiki/preproc.py#choose_calib) - calibration images visualization and selection.
  * [choose_science](https://github.com/astroumd/photometrypipeline/wiki/preproc.py#choose_science) - display science images for verification by user.
  * [mkmaster](https://github.com/astroumd/photometrypipeline/wiki/preproc.py#mkmaster) - make master calibration frames (bias, dark, flat).

## Main Reduction
* [autoproc.py](https://github.com/astroumd/photometrypipeline/wiki/autoproc.py) - **automated pipeline script**.
  * [autoproc](https://github.com/astroumd/photometrypipeline/wiki/autoproc.py#autoproc) - main function.

## Reduction Steps
* photopipe/reduction/steps - **reduction processing steps**.
### Prepare
  * [autopipedefaults](https://github.com/astroumd/photometrypipeline/wiki/Steps#prepare) - set commonly used variables to use throughout each step.
  * [autopipeprepare](https://github.com/astroumd/photometrypipeline/wiki/Steps#prepare) - update image headers and performs bias/dark subtraction.
    - [pipeprepare](https://github.com/astroumd/photometrypipeline/wiki/Steps#pipeprepare) - Normalize header keywords in FITS files.
    - [find_sats](https://github.com/astroumd/photometrypipeline/wiki/Steps#find_sats) - Creates a binary image detailing saturated pixels.
### Flatten
  * [autopipeimflatten](https://github.com/astroumd/photometrypipeline/wiki/Steps#flatten) - flatten data using flat with matching filter name.
    - [flatpipeproc](https://github.com/astroumd/photometrypipeline/wiki/Steps#flatpipeproc) - Check if flat is same size as data, then divide for correct filter.
### Make Sky
  * [autopipemakesky](https://github.com/astroumd/photometrypipeline/wiki/Steps#makesky) - combine sky flats based on filter type (sigma clipping for sources).
    - [call_skypipecombine](https://github.com/astroumd/photometrypipeline/wiki/Steps#call_skycombine) - calls `skypipecombine`
    - [skypipecombine](https://github.com/astroumd/photometrypipeline/wiki/Steps#skycombine) - Create sigma clipped median sky flat.
    - [medclip](https://github.com/astroumd/photometrypipeline/wiki/Steps#medclip) - Median iterative sigma-clipping.
    - [medclip2d](https://github.com/astroumd/photometrypipeline/wiki/Steps#medclip2d) - Median iterative sigma-clipping over 2d array.
    - [masked_interpolation](https://github.com/astroumd/photometrypipeline/wiki/Steps#masked_interpolation) - Interpolates over masked portion of array.
### Sky Subtraction 
  * [autopipeskysub](https://github.com/astroumd/photometrypipeline/wiki/Steps#skysub) - subtract both master sky and median.
    - [skypipeproc](https://github.com/astroumd/photometrypipeline/wiki/Steps#skypipeproc) - Subtract sky flat from data, then subtract median of that from remaining data. 
  * [autopipeskysubmed](https://github.com/astroumd/photometrypipeline/wiki/Steps#skysub) - subtract median, does NOT use master sky.
### Cosmic Ray Cleaning
  * [autopipecrcleanim](https://github.com/astroumd/photometrypipeline/wiki/Steps#crclean) - remove cosmic rays.
    - [cosmiczap](https://github.com/astroumd/photometrypipeline/wiki/Steps#cosmiczap) - Remove cosmic rays using Laplacian cosmic ray identification written in `cosmics.py`.
### Astrometry
  * [autopipeastrometry](https://github.com/astroumd/photometrypipeline/wiki/Steps#astrometry) - calculate astrometry of image files to fix WCS coordinates.
    - [astrometry](https://github.com/astroumd/photometrypipeline/wiki/Steps#astrometry) - Run `sextractor` and `scamp` to refine astrometric solution.
### Zero Point
  * [autopipezpoint](https://github.com/astroumd/photometrypipeline/wiki/Steps#zpoint) - calculates zero point and flux scale
### Stacking
  * [autopipestack](https://github.com/astroumd/photometrypipeline/wiki/Steps#stack) - stack images with SWarp.

## Automatic Processing Dependencies
* [autoproc_depend.py](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py) - **reduction processing dependencies**.
  * [findcals](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py#findcals) - Locates calibration files.
  * [write_fits](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py#write_fits) - Creates a FITS file.
  * [findsexobj](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py#findsexobj) - Find `sextractor` objects with optional inputs. Estimates seeing from stars found.  
  * [calc_zpt](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py#calc_zpt) - Find zeropoint using robust scatter.
  * [robust_scat](#robust_scat) - Calculate robust scatter and set the weight of those above this limit to 0.
  * [identify_matches](https://github.com/astroumd/photometrypipeline/wiki/autoproc_depend.py#identify_matches) - Use a kd-tree (3d) to match two lists of stars, using full spherical coordinate distances.