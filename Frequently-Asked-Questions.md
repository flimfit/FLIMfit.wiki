## Fitting
### How are the intensities calculated? What is the difference between `I0` and `I`?
The intensity images shown are integrated intensities, i.e the total sum of all the photon counts in all the time gates without any smoothing applied. The `I` parameter shows the integrated intensity, while the `I0` parameter gives the model intensity at t=0.

## Exporting Data
### How do I export the real lifetime (or other parameter values?)
Select the parameters you'd like to export from the list in the left hand bar and select `File>Export Images...`. Two files will be exported for each parameter and each image, one colour-mapped image and another called '* raw.tif' which is a floating point TIFF file which contains the true parameter values. You can open these files in ImageJ, Matlab or any other program. 

