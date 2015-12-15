## The Problem

Our client [Jared Miles](Jared Miles) has a problem. He wants to analyze planets orbiting stars that are extremely far away but the planets cannot be easily distinguished from its very bright star. 

![](http://i.imgur.com/vuZf9mD.png)

The huge mass of light is the star and the small light to the right of it is part of the telescope's [ASK SOMEONE FOR CONFIRMATION] reflective lighting. The data we want however is engulfed by the light around it and we need to reduce the noise down to an image like we see on the right in order to properly analyze the planet. Previously, this process took months but with the correct technology, we can reduce it down to hours.

## How Findr solves it

The way Findr solves this problem is by developing scalable infrastructure to run tens of thousands of telescope images through Jared's [image processing pipelines](https://bitbucket.org/jaredmales/acic/overview) for exoplanet detection. 
| Feature | Role |
| --------- | :---------------------------------------------------: |
| darkmaster | combines darks into a master dark image|
| darksub |subtract master dark from a science image |
| fitscent | Program to center an image based on coordinates (coordinates for images @ file_shifts.txt)|
| [klipReduce](http://makana.as.arizona.edu/acic/group__klipreduce.html) | Performs calculations for astrological reduction images. |

###Findr Workflow
![](http://i.imgur.com/kOUpF4O.png)

Using the tools that Jared gave us, Findr splits up the task of analyzing the FITS images into four general steps:

###Preprocessing
| Feature | Role |
| --------- | :---------------------------------------------------: |
|metadata.json|log output from findr.py - allows restart after metadata extraction point|
|metadata.tsv|log output from findr.py - allows restart after metadata extraction point|

###Processing
| Feature | Role |
| --------- | :---------------------------------------------------: |
|all_dark_median_norms_512w-256h.dat|Example norms from a centered 512x256px region - will likely disappear in final version|
|all_dark_median_norms_fullimg.dat|Example norms from a full img (1024x1024) region - will likely disappear in final version|
|all_sci_median_norms.dat|science norms for the first dataset bpic...04 (now integrated into pipeline)|
|file_shifts.txt|fileshifts, but outdated|
|file_shifts_NEW.txt|file shifts for first dataset bPic....04 (will become "example_file_shifts.txt"|
|file_strehl_NEW.txt|file qualities for first dataset bPic...04 (wil become "bPic_file_strehl.txt"|
|log_file.txt|example list of configs and their outputs|
|output.7z|example configs, compressed|
|param_sweeper.py|program to generate config files by sweeping across parameters|

###Main
| Feature | Role |
| --------- | :---------------------------------------------------: |
|darks.list|list of dark images, outputted by findr.py|
|findr.py|Program to preprocess (darksubtract, center)|
|findr_lib.py|Core library for the findr tools|
|metadata.json|Core library for the findr tools|
|metadata.tsv|Core library for the findr tools|
|sample.cfg|Important! Config file for findr|

###Workqueue
| Feature | Role |
| --------- | :---------------------------------------------------: |
|klipreduce_wq.py|program to distribute klipReduce tasks, configs, and consolidate results|
|wq_multiq_test.py|Test program to assign tasks to different workers selectively - will disappear|
|wq_test.py|Test program to get workers working|


