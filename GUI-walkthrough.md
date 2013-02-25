# GUI walkthough

## Abbreviations

* **FLIM**		Fluorescence Lifetime Imaging Microscopy
* **TCSPC**		Time Correlated Single Photon Counting
* **IRF** 		Instrument Response Function
* **TVB**		Time Varying Background
* **FOV** 		Field of View (synonymous to “image”)

## Menus

### File

1.	**New Window**:  open another instance of FLIMfit in new window.
2.	**Load FLIM Data**:  load single FOV image. The program recognizes FLIM file formats e.g. B&H and LaVision TCSPC OME-tiffs, ASCII .txt files and FLIMfit .raw files. 
3.	**Load FLIM Dataset**:  load multiple FOVs which may be analysed simultaneously. A folder of datasets should be selected. 
4.	**Load Polarisation Resolved Data**:  Load polarisation resolved data with two channels, recorded with perpendicular polarisations. Currently only supports B&H .sdt files.
5.	**Load Acceptor Images**:  load acceptor images that correspond to the loaded FLIM images. They may be used to segment based on both the donor and acceptor channel in inter-molecular FRET experiments and to plot the acceptor intensity. The acceptor images must contain the name of the corresponding FLIM file to be recognised. 
6. **Reload Data**: attempt to reload the currently loaded dataset. This can be useful when processing a dataset during acquisition when not all of the images had been acquired when the data was first loaded. This option requires that the data folders have been created in advance of the acquisition. 
7.	**Save FLIM Data**:  currently under development.
8.	**Save as Raw Dataset**:  save the currently loaded data as a .raw file which can be rapidly reloaded. 
9.	**Save Data Settings**:  save the data preprocessing, background and IRF settings in an XML file. This may be loaded into another dataset.
9.	**Load Data Settings**:  load data settings saved using **Save Data Settings**
10.	**Set Default Folder**:  Set the folder base folder where all file open/save dialogs should open in.
11.	**Import Plate Metadata**:  Load metadata associated with multi-well plate data, specifing the contents of each well. A specially formatted Excel document is expected.
12.	**Export Decay**:  Export the currently selected decay, fit and IRF displayed in the Decay tab in text format.
13.	**Export Initial Fit Parameters**:  Save the settings of the fitting parameter tabs in an XML file.
14. **Import Initial Fit Parameters**: Reload the  and then load it back when necessary by using  menu options.
14.	**Export Fit Results**:  Save fitting results in a HDF5 format, a standard scientific data format suitable for large datasets which may be loaded using ImageJ or other packages.
15.	**Export Fit Results Table**:  Save the mean and global fitted parameters as a text file.
16.	**Export Images**:  Export the fitted parameter images selected in the **Plot** tab as both colour-mapped images with colour bar and scale and floating point grayscale parameter image files (tiff images).
17.	**Export Histograms**:  Save the current data in the **Histogram** tab as a text file.
Fitting setups


###IRF
  
1.	**Load IRF**:  load an IRF from file. If an image is selected, all the pixels will be averaged into a single decay. 
2. **Load Spatially Varying IRF**: load a spatially varying IRF. An FLIM data file must be loaded with the same dimensions as the current dataset. Each decay in the IRF image will be used as the IRF for the corresponding pixel in the dataset. A 5x5 smoothing kernel is applied before loading. To use the spatially varying IRF, set IRF mode to *Spatially Varying IRF* in the **Advanced** Tab 
3.	**Set Delta Function IRF**:  use a delta-function IRF, i.e. the model functions will used without convolution. 
4.	**Estimate IRF Background**:  estimate and subtract the background of the IRF. The background is estimated by fitting a Gaussian with a constant background to the IRF. The fitted constant value is set to the background. 
5.	**Estimate IRF shift**:  estimate a time shift present in the loaded IRF relative to the true IRF due to, for example, colour effects in the detector. The chi2 value of a fit to the region currently selected is optimised by changing the IRF shift. 
6.	**Estimate G factor**:  estimate G factor using a dye sample with a short rotational correlation time. The G factor is estimated using the knowledge that the anisotropy is zero towards the end of the decay. This procedure is applied for Polarization resolved measurements only.


###Background 
 
1.	**Load Background image**:  load a spatially varying background from   disk file containing a single plane image matching the XY size of the loaded FLIM data. 
2.	**Load series of background image to smooth** load a set of single plane images and calculate a background image as an average generated for every pixel. A folder containing suitable image files of the same spatial dimensions as the current dataset must be specified is expected to select a folder containing suitable image files. 
3.	**Load Time Varying Background**:  load a time varying background. A single trace should be loaded from an exported decay.
4.	**Use Selected Region as Time Varying Background**:  Set the time varying background  to the average decay of the current selected region shown in the **Decay** tab.

###OMERO
 
1.	**Set Working Data**:  select the current Omero storage containing FLIM images – either Dataset or SWP Plate. The logon options include possibility to enter as different user (Switch User), and restore server connection (Restore Logon).
2.	**Load FLIM data: Single FOV**:  load a single FLIM image from the pre-set Omero storage.
3.	**Load FLIM data: Multiple FOVs**:  load multiple FLIM images from the pre-set Omero storage. These images shoulsd have the same XYZCT dimensions.
4.	**Load IRF (Single FOV)**:  calculate IRF from an image. A multi-plane Omero Image with the same XY dimensions and FLIM delays as the loaded FLIM data is expected. The data in this image are averaged over XY to produce 1-dimensional IRF signal.
5.	**Load IRF (Dataset Images to average)**:  get the IRF by choosing an Omero Dataset containing a set of single plane images with the values of FLIM delays (expressed in picoseconds) encoded in image names. This option is analogous to loading the IRF from disk folder (File menu, Load IRF item).
6.	**Load IRF (Annotation)**:  choose the IRF file among Omero Annotations of the current working data (Dataset or Plate). The files, including single-pixel B&H decays are loaded by the same procedure as when loading from the disk.
7.	**Load Background (single plane: Image)**:  load a background image. The corresponding single-plane image is expected. This is analogous to the Load Background Image item from the Background” menu.
8.	**Load Background (single plane: Dataset Images to smooth)**:  load a background image form the Dataset containing a set of single-plane images. This is analogous to the Load series of background image to smooth item in the Background menu.
9.	**Load Time Varying Background (Image)**:  load a TVB image. This is analogous to the Load Time Varying Background item in the Background menu.
10.	**Load Time Varying Background (Dataset Images)**:  load a TVB image from Omero Dataset. This is analogous to the above Load IRF (Dataset Images). Internally, the TVB data are set up to the XYT FLIM-cube formed by these images. The 1-dimensional time-dependent TVB signal is also calculated by binning these data over XY dimensions.
11.	**Export Fitting Results**:  store fitting results in Omero. In the FLIMfit, the results are stored as “double” XY parameter images (several for each FOV). When exporting these data to Omero, these parameter images are placed in the multi-plane “double” Omero image in the “channels” dimension. Other words, the OME dimension of each exported FOV results image is XY(FOV), Z=1, T=1, C = Nfit_params, where Nfit_params is the number fitted parameters. Fitted data are exported as new Omero container of same storage type as working data (either new Dataset or Plate) with the name derived from the name of the analysed working data. Postfix containing global time when fitting was performed is attached to these derived names.
12.	**Export Fitting Settings**:  attach the XML file containing fitting settings of the program, as File Annotation to the current working data (Dataset or Plate). Then, one can reload it back by using the Import Fitting Settings menu item.


##Data Parameters and Preprocessing

###Data
The settings in the tab relate to the data transformation before fitting and specify data acquisition parameters that are not stored in the data.
 
1.	**Smoothing**:  set up the kernel size for smoothing. The data will be smoothed by the XY convolution with a uniform square kernel of the size specified. 
To ensure that thresholding and background subtraction is unaffected the data is averaged rather than summed. This does not affect the weighting of either variable projection or maximum likelihood. A correction factor is applied to the χ2 value to adjust for the change in photon statistics. The equivalent binning setting in Becker and Hickl software is provided for reference. 


2.	**Integrated Min.**:  set up the integrated intensity threshold. Pixels which have an integrated intensity of less than Integrated Min will not be included in the fit. The integrated intensity is calculated accounting for any supplied background values and is not smoothed. (see formula (6))
3	Use Time Min and Time Max textboxes to define time limits of the FLIM signal. Time bins or gates with times less than Time Min. or greater than Time Max. will be excluded from the fit. This does not affect the integrated intensity image.
4.	**Counts/Photon**: specify the average number of counts recorded per detected photon event on the GOI. This is used to correct the χ2 value to account for the scaled Poissonian statistics [Time gated only], as follows 
5.	**Rep. Rate**:  set up the repetition rate frep of the laser used to acquire the data, in MHz. The pulse repetition period is then defined as T=1/ frep. This is used to correct for incomplete decays. Can cause significant artefacts if set incorrectly!
6.	**Gate Max.**:  define the saturation limit of the data. Pixels which have a time bin or gate with Gate Max or more counts will be excluded from the fit. This may be used to exclude saturated pixels - for 16-bit TCSPC a value of 65,536 should be used, for 12-bit time gated data a value of 4,096 should be used. Background values are not subtracted and no smoothing is applied.

###Background
The settings in this tab are used to set the background subtraction. These options subtract a background from the data before fitting so can affect the weighting.  
 
1.	**Background:** select the type of subtracted background. The following choices are available: 
	*	*None*: no background is subtracted from the data.
	*	*Single Value*: the value specified by Background value is subtracted uniformly from all the data. This is most commonly used to subtract a digital camera offset value in time gated data. 
	*	*Image*: A background image, loaded via the Background menu, is subtracted uniformly from every time bin or gate. This can be used to subtract a background that is not time dependent but varies across the image, e.g. from room light or non-uniformity in the camera. If no background is loaded.
	*	*TV Image*: A time varying background (TVB) image is subtracted as described in Time Varying Backgrounds (the background varies both in XY and in t.
2.	**Background Value**: the background value subtracted if *Single Value* is selected in **Background**.

###IRF
The settings in the tab relate to the Instrument Response Function (IRF) and its processing
 
1.	**IRF Type: specify the type of IRF loaded. The following choices are available**: 
	*	*Scatter*: true IRF gδ(t), recorded using e.g. a scattering sample or Raman scatter. 
	*	*Reference*: monoexponential decay recorded with a reference dye gR(t). 
	*	*Reference using deconvolution*: the reference IRF gR(t) is deconvolved from the mono-exponential τR decay using Richardson-Lucy deconvolution, and the result is used as delta-function IRF gδ(t) ?
2.	**Reference Lifetime**:  set up the lifetime τR of the reference decay loaded, will be used if IRF type is set to Reference.
3.	**Background**:  set up the value of IRF background that is subtracted from IRF signal before normalization (may be estimated automatically, see Estimate IRF Background option in the IRF menu). 
4	**BG is Afterpulsing**: specify if the background on the IRF is due to afterpulsing. If so, timebins from the IRF which are excluded from the fit using Time Min and Time Max are set to the background value and no background is subtracted from the IRF. This correctly compensates for afterpulsing in the data. 
5	**Time Min.**, **Time Max.**: set the time limits of the IRF signal. Time bins or gates in the IRF with times less than **Time Min.** or greater than **Time Max.** will be set to zero if Afterpulsing Correction is off or to the value specified by Background if Afterpulsing Correction is on.  
6.	**the IRF Shift**:  shift the IRF in time by the value specified. This shift is applied using cubic interpolation so sub-time bin values may be specified. This value may be estimated by using the Estimate IRF Shift menu option (see below).
7.	**G Factor**:  set up the G factor, i.e. the relative sensitivities of the parallel and perpendicular detector channels [Polarisation resolved data only]

## Fitting Parameters

###Lifetime
1.	**Global fitting: specify the scope of the global variables. The following choices are available**: 
	*	*Pixel-wise*: decays are fitted on a pixel-by-pixel basis
	*	*Image-wise*: global fitting is performed across each image individually, i.e. lifetimes are constant across each image
	*	*Global*: global fitting is performed across the entire dataset, i.e. lifetimes are constant across all images.  
2.	**Global Variable**:  confine the scope of the global fit to a particular metadata parameter (e.g. ‘Row’ or ‘Column’). If a parameter is selected all images with the same parameter value will be globally analysed together.
3.	**Global Mode: set up the method of global analysis. The following choices are available**: 
	*	*Global binning*: All pixels in the global fit are binned into a single decay. This decay is fitted to determine the global parameters. Each pixel is then fitted individually with the global parameters fixed linear least squares to determine the local variables. 
	*	*Global analysis*: All the pixels in the global fit are simultaneously analysed using variable projection [ref to paper]
4.	**No. Exp**:  set up the number of exponential decay components Nexp
5.	**No. Fixed**:  set up the number of fixed fluorescence lifetimes τk. The first No. Fixed values in the Initial Tau list are fixed. 
6.	**Fit contributions: set up the fitting mode for the amplitudes Ak (formula (3) and (4)). The following choices are available**: 
	*	*Fixed*: the fractions βk are fixed for corresponding amplitudes (set up by the textboxes appearing to the right)
	*	*Fit locally*: amplitudes are fitted locally, i.e. on a pixel-by-pixel basis
	*	*Fit globally*: - amplitudes are fitted globally, i.e. they are invariant across the image. Use this option when fitting a complex donor FRET model or polarisation resolved data. 
	*	*Fit globally (Grouped)*: use this option to fit a model where we have a mixture of several fluophores with complex decays. The lifetimes and contributions are specified in groups, indexed from zero. Within each group the lifetime and fractional contributions are invariant across the image but the fractional population of each group varies locally. The groups are specified using the Initial tau list.
7.	**Fit Reference**:  set up the fitting mode for the variable τR (formula (4)), as Fixed or Fitted. The reference lifetime is fitted globally. 
8.	**Initial Tau**:  choose the initial values of lifetimes. These are estimated automatically unless ‘Automatically estimate initial guesses’ is deselected. 


###Stray Light 
You can select the fitting scope of the “stray light” variables entering the model expressions (3-5), by choosing either Fixed, or Fitted Locally, or Fitted Globally. The scope is set for the following variables:
1.	**Offset**: A constant background value, Z in the formula (5)
2.	**Scatter**: A fast-light scatter contribution, S in the formulas (3) and (4)
3.	**TV Background**: A time-varying background contribution, V in the formula (5). Only used if a time varying background decay has been loaded. To include a constant TVB component, set to ‘Fixed’ and 1. 

###Anisotropy
These options are used to set up an anisotropy decay model if polarisation resolved data has been loaded. 
 
1.	**No Decays**:  specify the number of anisotropy correlation times to fit. 
2.	**No Fixed**:  specify the number of anisotropy correlation times that are fixed. The first No Fixed are fixed to the value specified in the Phi list.
3.	**Phi**:  specify the initial guesses and fixed values for the anisotropy correlation times. 

###FRET
These options are used to fit a complex-donor FRET decay model. In this model we assume that the donor fluorophore has two or more conformations with associated lifetimes whose FRET efficiencies are linked by their relative quantum yields. To use this mode Fit Contributions should be set to Fixed or Globally as we assume that the fractional contribution of the various donor species are invariant across the image. 
 
1.	**No. FRET Species**:  specify the number of different FRET conformations present. For example, for an intra-molecular FRET probe where there are likely to be two different conformations with different (but non-zero) FRET efficiencies, set this to two and set Include Donor Only to No. For an inter-molecular FRET probe where the unbound state will have a zero FRET efficiency, set this to one and set Include Donor Only to Yes. 
2.	**No. Fixed**:  set the number of FRET conformations which have fixed efficiencies. The first No. Fixed FRET efficiencies in the E list will be fixed.   
3.	**Include Donor Only**:  specify whether a donor-only contribution should be included, that is a contribution from a specifies which is not FRETing.

###Advanced 
1.	**No. Threads**:  set up the number of threads used in multi-threading processing. This is automatically set to the number of cores present on the local machine which in general is optimal.
2.	**Algorithm**: choose the method and the type of error function minimization. The following methods are available:  
	*	*Variable Projection*: Use separable fitting to minimise the mean-square error function. 
	*	*Maximum Likelihood*: Use the maximum likelihood fitting metric, only applicable to pixel-wise fitting. Use this option for fitting data with low count numbers, particularly TCSPC data. 
7.	**Weighting Mode**:  select the method of weighting the residuals entering the mean-square error function when using Variable Projection
	*	*Average Data*: Weight according to the average measured decay across the global scope. This is the default, and advised option.
	*	*Pixelwise Data*: Weight according the measured decay in each pixel. Can display significant bias at low photon counts. 
	*	*Model*: Weight according to the model decay. May lead to problems with convergence if initial estimates are significantly different from the true values.
1.	**Pulse Train Correction**:  specify whether incomplete decays should be included in the fit. In general this should only be disabled for testing and when fitting data simulated without incomplete decays.  
2.	**Auto Resampling**:  dynamically combine bins to ensure that there are at least 10 counts in each bin. This option is superseded by Maximum Likelihood fitting. 
3.	**IRF**: set up the type of IRF. The following choices are available: 
	*	*Single Point*: Use the same IRF for all pixels
	*	*Use SV IRF*: Use a spatially varying IRF that has been loaded from the IRF menu. Each pixel is fitted using the IRF from the corresponding pixel in the spatially varying IRF.
	*	*Use IRF shift map*: Use an IRF shift map that has been loaded from the IRF menu. The same IRF is used in each pixel, time shifted according to the shift map loaded. 
4.	**Live Fit**: dynamically refit the currently selected decay as fitted parameters are changed or the selected region is changed before a full fit has been performed.  
5.	 **Calculate Errors**: estimate confidence intervals on the global parameters based on the F statistic. This option should currently be considered experimental and significantly increases the fitting time.  