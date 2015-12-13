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





