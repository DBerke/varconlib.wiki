This page explains the process of measuring pair separations in stars, and fitting them across stars as a function of stellar effective temperature, metallicity, and surface gravity. To start with, we need a brief introduction to the star of the show, the `Star` class.

## Overview of `varconlib.Star` 
The `Star` class is used to hold all the information about a star and the fits performed on observations of it. Any information that pertains to all transitions or pairs across all observations is stored in NumPy arrays, making operations like applying CCD-position dependent wavelength corrections to measured wavelengths as simple as subtracting two arrays. Each row corresponds to data from a single observation, while each columns contains data from a single transition (or pair) across all observations. (Individual instances of pairs/transitions fitted twice in adjacent echelle orders have their own columns.) The number of columns in the array is thus the number of transitions or pairs (depending on the array) which are found in the `final_transitions_selection.pkl` and `final_pairs_selection.pkl` files, while the number of rows is equal to the number of observations of the star.

To help with finding the data for specific transitions or pairs, `Star` contains the following useful methods, each of which come in a "transition" and "pair" version:
* `t_label, p_label`: take an integer and returns the label of the transition/pair at that row of an array. E.g. (where `hd117618` is an instance of `Star` constructed using data from HD 117618):
    ```
    $ hd117618.t_label(0)
    >>> '4205.650Cr1_15'
    $ hd117618.p_label(0)
    >>> '4205.650Cr1_4210.786Fe1_15'
    ```
    Note that the number of transitions and pairs are not equal for HARPS data (and not likely to be in general). The lengths can be found as:
    ```
    $ len(hd117618.transitionsList)
    >>> 295
    $ len(hd117618.pairsList)
    >>> 651
    ```
* `t_index, p_index`: take a transition or pair label, and return the index number of the column associated with it. E.g.:
    ```
    $ hd117618.t_index('4937.713Cr1_37')
    >>> 199
    $ hd117618.p_index('4683.218Ti1_4684.870Fe1_30')
    >>> 165
    ```

### Initializing a `Star`
1. Measure the wavelength of each transition in all observations using `find_transitions.py`, which uses the expected wavelengths from BERV + stellar RV to find the absorption features to measure. Fit results are saved as pickled (and compressed) `GaussianFit` objects.
2. When an instance of `Star` is created by compiling the results for all observations from a star the following arrays are created:
    - `fitMeansArray`: the raw measured wavelength of each transition.
    - `fitErrorsArray`: the uncertainty for each fit.
    - `fitOffsetsArray`: the difference in velocity between the measured wavelength and the wavelength as naïvely calculated from the transition energy and the radial velocity Doppler shift.
    - `ccdCorrectionsArray`: the correction to be applied to each measured wavelength based on where it was measured on the CCD, from the work of Milacović et al. (2020).
    - `fitOffsetsCorrectedArray`: created by subtracting the Milaković corrections from the velocity offsets, `fitOffsetsArray - ccdCorrectionArray`.
    - `fitMeansCCDCorrectedArray`: created by subtracting the Milaković corrections from the raw measured wavelengths, `fitMeansArray - ccdCorrectionArray`.
    - `obsRVOffsetsArray`: a 1D array containing the median of the values of each row in `fitOffsetsCorrectedArray`. What this does is find a normalization factor for each observation that is sensitive to changes in radial velocity of the star between observation, such as from exoplanets.
    - `fitOffsetsNormalizedArray`: created by subtracted the normalization factor for each observation from all transitions offsets in that observation, e.g., `fitOffsetsCorrectedArray - obsRVOffsetsArray`. This removes changes in radial velocity from transition offsets. This step is *not* applied to the raw wavelengths, since the differential pair separations are not affected by changes in radial velocity.

## Using `multi_fit_stars.py` (work in progress!)

- For transitions:
	1. For each transition, use the weighted mean value for each star, and the maximum of either the error on the mean or the error on the weighted mean, to fit the offset from fitOffsetsNormalizedArray across all stars as a function of stellar T_eff, [Fe/H], and log g. Simultaneously find the remaining systematic error while self-consistently excluding outliers at the 2.5 sigma level.
	2. Use the model function, the coefficients determined for each transition, and the star's stellar parameters to calculate a model value of the shift (stored in transitionModelArray) to apply to each transition for that star, creating transitionModelOffsetsArray.
	3. Using this information, mask any individual transition measurements which are outliers (transitionsOutliersMask), and apply this same mask to fitErrorsArray to get transitionModelErrorsArray.
	4. Save the sigma_sys values found for each transition in a two-row (pre, post) array, transitionSysErrorArray.
- For pairs:
	1. Using transitionOutliersMask to mask 2.5-sigma outlying transitions in fitMeansCorrectedArray (as determined by the model and the star's parameters), measure pair velocity separation between each pair of transition wavelengths (after Milaković corrections) where neither transition is an outlier in pairSeparationsArray, with pairSepErrorsArray being the quadrature sum of the statistical error of both transitions.
	2. Externally, for each pair use the weighted mean value for each star, and the maximum of either the error on the mean or the error on the weighted mean, to fit the value across all stars as a function of stellar T_eff, [Fe/H], and log g. Simultaneously, find the remaining systematic error while self-consistently excluding outliers at the 4 sigma level.
	3. Use the model, the coefficients determined for each pair, and the star's stellar parameters to calculate a model value for each pair for that star (pairModelArray).
	4. Mask any outliers at the 5-sigma level with pairOutlierMask.
	5. Create pairModelOffsetsArray by subtracting the calculated model values,  and pairModelErrorsArray with the associated statistical errors masked by pairOutlierMask.
	6. Save the sigma_sys values found for each pair in a two-row (pre, post) array, pairSysErrorArray.