**Plan for what fields there should be in data metrics database.**

Image and header keyword associated fields

* Fits file name.
* CCDSUM -- Effectively tells you the binning of image.  Can translate values such as '1 1' to 1x1 binning, etc.
* NCCDS -- Number of CCDs.  May only be necessary for 90Prime?
* NAMPS -- Number of amplifiers.
* DATE-OBS -- UTC Calendar data when shutter opened.  Should be combined with TIME-OBS.
* TIME-OBS -- UTC time at start of exposure.  Should be combined with DATE-OBS.