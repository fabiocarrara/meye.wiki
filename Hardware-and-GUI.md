
# HARDWARE REQUIREMENTS
Ideally, any plug&play USB camera should work. We tested only USB [M12 lens ](https://en.wikipedia.org/wiki/S-mount_(CCTV_lens)) near-[infrared](https://en.wikipedia.org/wiki/Infrared) (850nm and 940nm) webcams. These webcams are really cheap and can be found easily online. The setup used in humans is composed of:
* _**[USB CAMERA](https://www.amazon.it/gp/product/B08GLRY4LJ/ref=ppx_yo_dt_b_asin_title_o00_s00?ie=UTF8&psc=1)**_ (Remove or cover the light sensor on this camera to keep active the IR LEDs)
* _**[VARIFOCAL OBJECTIVE](https://www.amazon.it/TOOGOO-obiettivo-pollici-varifocale-sicurezza/dp/B07BNJCD18/ref=dp_prsubs_1?pd_rd_i=B07BNJCD18&psc=1)**_ 
* _**[IR LIGHT SOURCE](https://www.amazon.it/gp/product/B01M0DBHOB/ref=ppx_yo_dt_b_asin_title_o05_s00?ie=UTF8&psc=1)**_ (Remove or cover the light sensor on this illuminator to keep active the IR LEDs)
* _**[IR POWER SUPPLY](https://www.amazon.it/gp/product/B01AA83VHA/ref=ppx_yo_dt_b_asin_title_o05_s01?ie=UTF8&psc=1)**_

Depending on the arrangement of your setup, you should buy a [camera tripod](https://www.amazon.com/UBeesize-Horizontal-Adjustable-Recording-Photography/dp/B085ZD5QRZ/ref=sr_1_20?dchild=1&keywords=camera+tripod&qid=1615534831&sr=8-20). 
For stable recordings use a head fixation system:
* [Chin rest](https://github.com/nimh-nif/SCNI_Toolbar/wiki/RestEasy:-An-open-source-chin-rest-for-human-psychophysics-experiments) on humans
* [Head fixation system](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5075450/) on mouse 


# GUI
## DEMOS

[[images/DEMOS.png|alt=Demo Section]]

The DEMOS section contains three buttons to see prerecorded [pupillometry](https://en.wikipedia.org/wiki/Pupillometry) files:
* _**Human**_: Prerecorded [Human](https://en.wikipedia.org/wiki/Human) [eye](https://en.wikipedia.org/wiki/Eye)
* _**Mouse**_: Prerecorded [Mouse](https://en.wikipedia.org/wiki/Mouse) eye
* _**2P Mouse**_: Prerecorded mouse eye during [2-photon](https://en.wikipedia.org/wiki/Two-photon_excitation_microscopy) [calcium imaging](https://en.wikipedia.org/wiki/Calcium_imaging)

## INPUT

[[images/INPUT_FILE.png|alt=Input File]]

[[images/INPUT_CAMERA.png|alt=Input Camera]]

This section allows to choose a file from the hard disk or enable real-time input videos:
* _**Choose File**_ [allows to load a movie from the hard disk] _**NOTE**: files are not uploaded, they will be loaded locally on the browser._
* _**Enable Webcam**_ [allows access to a computer webcam. If there is more than one webcam connected to the computer, the browser will ask which webcam to use.]

## MODEL

[[images/MODEL.png|alt=Model Section]]

Dropdown menu that allows choosing different [[models|MEYE-Models]]

## ROI

[[images/ROI.png|alt=ROI Section]]

[Region Of Interest](https://en.wikipedia.org/wiki/Region_of_interest) management section (In the video is the red square):
* _**X, Y**_: the origin of the ROI in pixels. The lower-left corner
* _**Size**_: The size of the ROI in pixels. The ROI must be squared
* _**Track Pupil**_: [This function allows to enable/disable the pupil's tracking. It is designed to keep the pupil in the middle of the ROI. This function enhances performances and allows tracking the eye's movements.]

You can also adjust ROI size, and position using [Drag&Drop](https://en.wikipedia.org/wiki/Drag_and_drop) commands in the video. The bottom right corner is used to resize the ROI. The upper left corner is designed to resize the ROI.

## PREPROCESS

[[images/PREPROCESS.png|alt=PREPROCESS Section]]

Image enhancements tools, allowing the manual editing of image parameters:

* _**Contrast**_ Slider that allows to change the image contrast
* _**Brightness**_ Slider that allows to image brightness
* _**Gamma**_ Slider that allows to image gamma
* _**Invert**_ Checkbox that allows to divert image color (useful in particular in 2-photon experiments)
* _**Reset**_ Button to restore default values

## PREVIEW

[[images/PREVIEW.png|alt=Preview Section]]

This section contains the real-time preview of the ROI image with all the preprocessing applied.

## PREDICTIONS

[[images/PREDICTION.png|alt=Prediction Section]]

This section allows adjusting the output of MEYE. 
* _**Periods (ms)**_: allows deferring each frame's processing. This function is generally used to stabilize framerate.
* _**Threshold**_: This value adjusts the sensibility of the predictions. Lower values are more liberal in the prediction, aiming to overestimate the pupil's real size. Higher values tend to produce masks with a more strict criterion and underestimate the real pupil size.
* _**Morphology**_: enables/disables the [Mathematical Morphology](https://en.wikipedia.org/wiki/Mathematical_morphology) postprocessing

## TRIGGERS

[[images/TRIGGERS.png|alt=Triggers Section]]

This section allows controlling the input trigger events during recording or streaming videos.
Triggers can be accessed through keystroke: _**Trigger_1**_ (Q),  _**Trigger_2**_ (W),  _**Trigger_3**_ (E),  _**Trigger_4**_ (R).
An alternative way to trigger keystrokes using Arduino is described [[here| Triggering]].

## OPTIONS

[[images/OPTIONS.png|alt=Options Section]]

* _**Clear on Resume**_: enable/disable clear the recorded data when resuming the video.

## LINKS

[[images/LINKS.png|alt=LINKS Section]]

This section contains useful links:
* _**Manual**_ MEYE user manual
* _**License GPLv3**_ Link to GPLv3 License
* _**AVI Converter**_ Free web page to convert .AVI into MP4 format
* _**GitHub Project**_ Link to the GitHub Repository of the project
* _**Report Bugs**_ If you find a bub please refer to this link


## PLOT 

[[images/PLOT.png|alt=Plot Section]]

This section contains the real-time data plot. 
* _**Auto-Update**_: enable/disable real-time data plot
* _**Show only N last samples**_: enable/disable real-time plot for only the N last samples
* _**Smooth Lines**_: Visual filter of the traces
* _**Update Plot**_: Manual update of the plot

> **WARNING**: The plot auto-update feature can hugely affect the frame rate. We recommend turning off this feature if real-time and/or high-framerate applications are required. Enabling 'Show only X last samples' greatly reduces the impact on framerate.

## DATA

[[images/DATA.png|alt=Data Section]]

Table with a real-time preview of the acquired data.  
* _**Auto-Update**_: enable/disable real-time data table
* _**Update Table**_: Manual update of the table
* _**Clear Data**_: Delete all the acquired data
* _**Export to CSV**_: Write data to [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) file

> **WARNING**: The table auto-update feature can partially affect the frame rate. We recommend turning off this feature if real-time and/or high-framerate applications are required.
