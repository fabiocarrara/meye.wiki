This section lists the best practices to use MEYE.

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



# Hardware
## IR Illuminators
The most important factor in obtaining the best performances is to use the right illumination.
There are plenty of possible solutions to illuminate the eye properly in infrared light.
For now, we employed only IR-LED because they provide a stable, invisible, and powerful light.
Infrared light illuminators commonly mount two different kinds of LED: 
* **850nm** the most frequently used in [CCTV](https://en.wikipedia.org/wiki/Closed-circuit_television) applications. The majority of the cameras perform very well using this kind of illuminator. Even non-night vision cameras have a certain degree in detecting this light, particularly after the removal of IR-cut filters. One of the downsides of this kind of LED is that they produce a [faint red glow](https://ipvm-uploads.s3.amazonaws.com/uploads/embedded_image/eada873801f48ddfb315cc20e6763dc5a276ca81864d0e4efe510963dc7d98a9/23394014-b9f4-4fb1-b76a-dcb38224176f.png) in the visible spectrum that is detected by the subject, and it can interfere with some experiment. We use these LEDs in almost all kinds of experiments.
* **940nm** These kinds of LED do not emit any detectable visible light, but not all cameras detect this wavelength. For this reason, before buying a 940nm illuminator, double-check if the camera is suitable for these wavelengths. We use these LEDs only in experiments in which the subjects wear [VR headsets](https://en.wikipedia.org/wiki/Virtual_reality_headset).

Independently of the wavelength used, a sufficient amount of light is critical to obtain stable and reliable performance. This is achieved by tuning both exposure time and LED power. Generally, we prefer to change image exposure instead of modulating light power. 

Another possible factor in achieving better results is using LED matrices. This is because tiny light sources tend to produce powerful corneal glint on the eye, which sometimes can interfere with pupil detection. We trained CNN to ignore glints, even though occasionally you can experience artifacts given by this reflection. The advice is to keep the glint away from the pupil, if possible.

## Cameras and Objectives
On principle, any USB camera is suitable for pupillometry using MEYE, even though not all the cameras can image the eye with the proper resolution and at the right distance. This depends on the objective mounted on the camera. We prefer to use M12 USB cameras because they are generally cost-effective, and you can use the same camera on different setups, just changing the objective. Another solution is to use a varifocal lens, so that focus, zoom, and aperture can be adjusted as required. For mice, we use a 22 mm lens. For humans, we use a varifocal lens. Cameras with higher resolutions require less strict requirements for the lens because the eye is composed of a higher number of pixels than cameras with lower resolutions. Our advice is to zoom until the eye is composed of a square with at least 128x128 pixels. We mount cameras on manual micrometric manipulators so that the camera position can be adjusted accurately from subject to subject. Many other possible solutions are also adequate. 


## Chinrest
Our advice in humans is to use Chinrests. Even if, in principle is possible to perform pupillometry with non-head-fixed subjects, the best practice is to stabilize the head using Chinrests. There are a lot of cheap solutions, like [this](https://github.com/nimh-nif/SCNI_Toolbar/wiki/RestEasy:-An-open-source-chin-rest-for-human-psychophysics-experiments) or [this](https://www.opt.uh.edu/research-at-uhco/uhcotech/headspot/).

# Common Issues
## Underestimation/Overestimation of Pupil Size
This issue is given most probably by non-sufficient illumination of the eye. 
One possible solution is to adjust the illumination of the eye or the exposure of the camera.
If this is not possible we suggest using the image enhancement tools, modulating luminance, contrast, and gamma.
In 2-photon experiments try to invert the image colors.
If this is not possible or does not resolve the problem, you can try to change the [[ prediction threshold | Hardware-and-GUI#PREDICTIONS]]. This tool can be found on the left side of the GUI, under the PREDICTION menu (see below).

## Multiple Pupils Detection
This is a common issue that we resolved using mathematical morphology. If you experience this issue, try enabling the checkbox "morphology" and/or adjusting the threshold. These tools can be found on the left side of the GUI, under the [[ PREDICTION | Hardware-and-GUI#PREDICTIONS]] menu.

[[images/PREDICTION.png|alt=Prediction Section]]

## Reading .AVI Files
For now, there is no way to perform offline pupillometry on .avi files using the web app. This is due to HTML5 programming policies and does not depends on us.
There are two possible workarounds for this problem:
   * Using the Python 3 Jupyter Notebook for offline pupillometry: [pupillometryOfflineVideos.ipynb](https://github.com/LeonardoLupori/meye/blob/notebookForOffline/pupillometryOfflineVideos.ipynb).
   * Converting the .avi file to another [HTML5 supported format](https://en.wikipedia.org/wiki/HTML5_video).


## Other Issues
If you experience other issues, please feel free to contact us. We would be happy to help you.

**mzzrff@gmail.com**
 
