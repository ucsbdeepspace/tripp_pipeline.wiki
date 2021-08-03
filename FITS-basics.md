### *** AN UNDERSTANDING OF PYTHON IS ASSUMED IN THIS INTRODUCTION ***
A FITS file is a complicated image file that, along with the image itself, contains information about the conditions in which an image was taken, along with any other information that one may desire to put in it. It is a versatile tool that astronomers use for observational data.

SAO DS9 - a program designed to view and work with FITS files

### HEADER DATA
When someone references Header data, what they are usually referring to is the data that comes with the fits file that contains all of the details about the observing conditions in which the image was taken. Such information can include the time and location at which the images were taken, the CCD specifications and much more. Different telescope sites process the image in different ways, and will therefore have some different values in their header data, but some core information is always there.

How to access the header from python:

`from astropy.io import fits`

`file_path = "/path/to/fits/file/"`

`hdul = fits.open(file_path)`

When you print the hdul, you will see that it is a list of file objects i.e., there are multiple files contained in the `.fits` file. The header data is located in the image often called the "Science" image. This can be called with either the indices `['SCI']` or `[0]`, depending on what site the images are from (LCO uses `['SCI']`).

`header = hdul["SCI"].header`

This output is your image header. For the other files contained in the HDUL, visit the respective telescope site's website.

### Writing to a FITS file
