# Time Gated FLIM Checklist

## Before imaging

1. Check **calibration files**
    * **Library IRF** for this HRI with chosen gate width and gain and relay magnification
    * **Delay box calibration** at the repetition rate of the laser
    * **Plate definition file** (XPLT)?

2. Check **HRI triggering **
    * Using oscilloscope, should be stable pulse to pulse
    * Check triggering, gate settings are consistent
  
3. Make sure condenser is optically blocked (they fluorescence in the blue)

4. Check **laser power stability**
    * Measure after fibre
    * Always use **single mode fibre**
    * Coupling efficiency should be 40-50%
        * Check beam profile and fibre end face
    * Check for slow drift, fluctuations on 0.1-1Hz scale in particular

5. Measure mono-exponential **reference dye** to obtain t0 and check system

    * Use 25ps gate spacing
    * Fit reference dye *before starting imaging. Should have flat residuals*
    * Check for mono-exponential decay, correct lifetime

## Setting up imaging

1. Choose **gating strategy**
    * Choose ~7 gates, more when sample lifetime is poorly characterised
    * One in rising edge, one at peak and rest distributed logarithmically
    * Fewer, correctly chosen gates maximises lifetime resolution per unit time
    * Example picture

2. Set **gate width**
    * Maximise gate width 
    * Ensuring last gate does not catch rising edge of next pulse 
3. Set **integration time **
    * Brightest sample should fill ~¾ of camera dynamic range
4. Set number of **accumulated frames **
    * Ensure sufficient photon flux in dimmest ROI
    * Make sure that background recorded in same way.

## During imaging
1. Monitor **laser power** level
2. Pray to the FLIM gods 

## After imaging
1. Repeat **reference dye** measurement
2. Measure **camera background **
    * Record a series of ~100 images with laser shuttered
    * Use same integration time
5. Acquire images of **untransfected cells** USIC
6. Acquire background image of **empty dish with imaging media** USIC
7. Check **laser power level**

# Details

## Choosing a reference Dye measurements

* Reference dye should be a **bright, mono-exponential fluorophore**
* **Suggestions** for common imaging channels
    * **CFP channel**: Green chromaslide
    * **YFP channel**: Green chromaslide
    * **GFP channel:** Green chromaslide
    * **RFP channel:** Rhodamine 6G
* **Chromaslides** are good when monoexponential as no anisotropy artefacts
* Reference dyes should be **dissolved directly in water**
    * Mixed solvents can lead to multi-exponential decay
* Use **low concentration**, 10uM generally good
    * Avoid inner filter, re-absorbtion

## Choosing gain settings
* **Maximise gain** on HRI
    * Reduces excess noise

* Use ND filters such that you get **2-3 digital counts per photon**. 
    * Characterise the HRI with a known flux (see Doug’s thesis)  

## Creating a library IRF

* **Overview**
    * Measurement of the temporal profile of an HRI for particular settings
    * **Caution**  Take care to minimise the light exposure on the HRI at all times   

* **Measurement**
    * Set up for widefield imaging with HRI of interest
    * Use filter cube with achromatic beamsplitter with ~OD5 of absorptive ND filters
    * Focus light on glass slide (~4% reflection)
    * Record the temporal profile with 25ps gate spacings
    * Record 100 laser off background images with same integration time

* **Create library IRF file**
    * Load measured IRF as FLIM data
    * Load camera background
    * Check for decay artefacts 
    * Select small central region of image
    * Select Tools>Create SV IRF...
    * Add to instrument calibration repository
