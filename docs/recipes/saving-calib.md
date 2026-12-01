# Saving and loading calibration data


## In PCOT graphs

We will often use calibration data captured from one image to calibrate other
images. While work on this is limited at the moment, the basics are there and
hopefully won't change too much.

The data from a **reflectance** node can be output to a **sink**, where it can
be saved. **Make sure you save it as as PARC file**.

![!Calibration node with a sink](screenshots/saving_calib_graph.png)


![!Sink node view - note the save button](screenshots/saving_calib_sink.png)


This data can then be loaded into an input using the PARC input method:

![!Input 1 view with PARC method open and data selected](screenshots/saving_calib_parc.png)


It can then be used to calibrate a different image provided
it has the same bands:

![!Graph showing input 0 with an image and input 1 with calibration data](screenshots/saving_calib_loading.png)


## Scripting

All of this is easily achievable within a script, but for now that's beyond
the scope of this document.
