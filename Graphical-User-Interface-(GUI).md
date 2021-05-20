# GUI
In this section, the various commands and buttons for using the web GUI are explained.

The GUI is composed of the following menus:
* [Input (Camera)/(file)](#input)
* [Model](#model)
* [Demos](#demos)
* [Prediction](#prediction)
* [Triggers](#triggers)
* [Options](#options)
* [Input Preview](#input-preview)
* [ROI](#roi)
* [Preprocess](#preprocess)
* [Plot](#plot)
* [Data](#data)
* [Links](#links)

## INPUT

[[images/INPUT_FILE.png|alt=Input File]]

[[images/INPUT_CAMERA.png|alt=Input Camera]]

This section allows to choose a file from the hard disk or enable real-time input videos:
* _**Choose File**_: allows to load a movie from the hard disk  
> **NOTE**: files are not uploaded, they will be loaded locally on the browser.
* _**Enable Webcam**_: allows access to a computer webcam. If there is more than one webcam connected to the computer, the browser will ask which webcam to use.


## MODEL

[[images/MODEL.png|alt=Model Section]]

Dropdown menu that allows choosing different [[models|MEYE-Models]].


## DEMOS

[[images/DEMOS.png|alt=Demo Section]]

The DEMOS section contains three buttons to see prerecorded [pupillometry](https://en.wikipedia.org/wiki/Pupillometry) files:
* _**Human**_: Prerecorded [Human](https://en.wikipedia.org/wiki/Human) [eye](https://en.wikipedia.org/wiki/Eye)
* _**Mouse**_: Prerecorded [Mouse](https://en.wikipedia.org/wiki/Mouse) eye
* _**2P Mouse**_: Prerecorded mouse eye during [2-photon](https://en.wikipedia.org/wiki/Two-photon_excitation_microscopy) [calcium imaging](https://en.wikipedia.org/wiki/Calcium_imaging)

## PREDICTION

[[images/PREDICTION.png|alt=Prediction Section]]

This section allows adjusting the output of MEYE. 
* _**Periods (ms)**_: allows deferring each frame's processing. This function is generally used to stabilize framerate.
* _**Threshold**_: This value adjusts the sensibility of the predictions. Lower values are more liberal in the prediction, aiming to overestimate the pupil's real size. Higher values tend to produce masks with a more strict criterion and underestimate the real pupil size.
* _**Morphology**_: enables/disables the [Mathematical Morphology](https://en.wikipedia.org/wiki/Mathematical_morphology) postprocessing. Enabling this function allows refining the predicted pupil area by eliminating duplicated predictions.


## TRIGGERS

[[images/TRIGGERS.png|alt=Triggers Section]]

This section allows controlling the input trigger events during recording or streaming videos.
Triggers can be accessed through keystrokes:  
* _**Trigger_1**_: (Q),  
* _**Trigger_2**_: (W),  
* _**Trigger_3**_: (E),  
* _**Trigger_4**_: (R).  

An alternative way to trigger keystrokes using Arduino is described [[here| Triggering]].


## OPTIONS

[[images/OPTIONS.png|alt=Options Section]]

* _**Clear on Resume**_: enable/disable clear the recorded data when resuming the video.


## INPUT PREVIEW

[[images/PREVIEW.png|alt=Preview Section]]

This section contains the real-time preview of the ROI image that is fed to the model for predictions. This image has all the preprocessing steps applied so that the user can have visual feedback while optimizing the preprocessing parameters.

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
* _**Contrast**_: Slider that allows to change the image contrast;
* _**Brightness**_: Slider that allows to image brightness;
* _**Gamma**_: Slider that allows to image gamma;
* _**Invert**_: Checkbox that allows to invert image color (useful in particular in 2-photon experiments);
* _**Reset**_: Button to restore default values.


## PLOT 

[[images/PLOT.png|alt=Plot Section]]

This section contains the real-time data plot. 
* _**Auto-Update**_: enable/disable real-time data plot;
* _**Show only N last samples**_: enable/disable real-time plot for only the N last samples;
* _**Smooth Lines**_: Visual filter of the traces;
* _**Update Plot**_: Manual update of the plot.

> **WARNING**: The plot auto-update feature can hugely affect the frame rate. We recommend turning off this feature if real-time and/or high-framerate applications are required. Enabling 'Show only X last samples' greatly reduces the impact on framerate.

## DATA

[[images/DATA.png|alt=Data Section]]

Table with a real-time preview of the acquired data.  
* _**Auto-Update**_: enable/disable real-time data table;
* _**Update Table**_: Manual update of the table;
* _**Clear Data**_: Delete all the acquired data;
* _**Export to CSV**_: Write data to [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) file.

> **WARNING**: The table auto-update feature can partially affect the frame rate. We recommend turning off this feature if real-time and/or high-framerate applications are required.


## LINKS

[[images/LINKS.png|alt=LINKS Section]]

This section contains useful links:
* _**Manual**_: MEYE user manual;
* _**License GPLv3**_: Link to GPLv3 License;
* _**AVI Converter**_: Free web page to convert .AVI into MP4 format;
* _**GitHub Project**_: Link to the GitHub Repository of the project;
* _**Report Bugs**_: If you find a bug please refer to this link.
