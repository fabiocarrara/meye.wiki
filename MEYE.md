
MEYE tool is a free and open-source tool to perform [pupillometry](https://en.wikipedia.org/wiki/Pupillometry) in real-time (or on videos) in different subjects (human and mice) and in different experimental conditions (head-fixation, virtual reality, [2-photon](https://en.wikipedia.org/wiki/Two-photon_excitation_microscopy) [calcium imaging](https://en.wikipedia.org/wiki/Calcium_imaging) ...)
To access MEYE visit the page [pupillometry.it](https://www.pupillometry.it).
Wait until the GUI loading and the [CNN](https://en.wikipedia.org/wiki/Convolutional_neural_network) model is finished. Once loaded, you can use MEYE without any internet connection.
MEYE has been tested on [Microsoft Edge](https://www.microsoft.com/en-us/edge), [Mozilla Firefox](https://www.mozilla.org/en-US/firefox/new/) and [Google Chrome](https://www.google.com/chrome/?brand=BNSD&gclid=CjwKCAiAsOmABhAwEiwAEBR0Zjw-o6Wv4nA7GD7v4FDw_8J7ZMMEpoOXZT7BFE7b-QlFlgxSAzAhgBoCfeUQAvD_BwE&gclsrc=aw.ds).

## DEMOS
The demos section contains three buttons to see prerecorded [pupillometry](https://en.wikipedia.org/wiki/Pupillometry) files:
* Human: Prerecorded [Human](https://en.wikipedia.org/wiki/Human) [eye](https://en.wikipedia.org/wiki/Eye)
* Mouse: Prerecorded [Mouse](https://en.wikipedia.org/wiki/Mouse) eye
* 2P Mouse: Prerecorded mouse eye during [2-photon](https://en.wikipedia.org/wiki/Two-photon_excitation_microscopy) [calcium imaging](https://en.wikipedia.org/wiki/Calcium_imaging)

## INPUT
This section allows to choose a file from the hard disk or enable real-time input videos:
* Choose File [allows to load a movie from the hard disk]
* Enable Webcam [allows access to a computer webcam. If there is more than one webcam connected to the computer, the browser will ask which webcam to use.]

## MODEL
Dropdown menu that allows choosing different models [coming soon...]

## ROI
[Region Of Interest](https://en.wikipedia.org/wiki/Region_of_interest) management section (In the video is the red square):
* X, Y: the origin of the ROI in pixels. The lower-left corner
* Size: The size of the ROI in pixels. The ROI must be squared
* Track Pupil [This function allows to enable/disable the pupil's tracking. It is designed to keep the pupil in the middle of the ROI. This function enhances performances and allows tracking the eye's movements.]

You can also adjust ROI size, and position using [Drag&Drop](https://en.wikipedia.org/wiki/Drag_and_drop) commands in the video. The bottom right corner is used to resize the ROI. The upper left corner is designed to resize the ROI.

## PREDICTIONS
This section allows adjusting the output of MEYE. 
* Periods (ms): allows deferring each frame's processing. This function is generally used to stabilize framerate.
* Threshold: This value adjusts the sensibility of the predictions. Lower values are more liberal in the prediction, aiming to overestimate the pupil's real size. Higher values tend to produce masks with a more strict criterion and underestimate the real pupil size.
* Morphology: enables/disables the [Mathematical Morphology](https://en.wikipedia.org/wiki/Mathematical_morphology) postprocessing

## TRIGGERS
This section allows controlling the input trigger events during recording or streaming videos. Triggers can be accessed through keystroke: Trigger_1 (T),  Trigger_2 (Y).

## OPTIONS
* Clear on Resume: enable\disable clear the recorded data when resuming the video.

## PLOT 
This section contains the real-time data plot. 
* Auto-Update: enable\disable real-time data plot.
* Show only N last samples: enable\disable real-time plot for only the N last samples
* Smooth Lines: Visual filter of the traces
* Update Plot: Manual update of the plot

**WARNING** This feature can affect the frame rate. We recommend turning off this feature if a high frame rate is required and real-time applications. Enabling 'Show only X last samples' greatly reduces the impact on framerate.

## DATA
Table with a real-time preview of the acquired data.  
* Auto-Update: enable\disable real-time data table.
* Update Table: Manual update of the table
* Clear Data: Delete all the acquired data
* Export to CSV: Write data to [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) file

**WARNING** This feature can affect the frame rate. We recommend turning off this feature if a high frame rate is required and real-time applications.




