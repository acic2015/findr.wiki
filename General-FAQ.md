##Common Questions

* [Why doesn't it work on HPC?](https://github.com/acic2015/findr/wiki/General-FAQ#why-doesnt-it-work-on-hpc)

* [Who is Jared Males?](https://github.com/acic2015/findr/wiki/General-FAQ#who-is-jared-males)

* [Who worked on this project?](https://github.com/acic2015/findr/wiki/General-FAQ#who-worked-on-this-project)

* [What is the creative licensing?](https://github.com/acic2015/findr/wiki/General-FAQ#what-is-the-creative-licensing-on-this-project-is-it-open-source-for-me-to-use)

* [It won't run on my cloud service, help.](https://github.com/acic2015/findr/wiki/General-FAQ#it-wont-run-on-my-cloud-service-help)


### Why doesn't it work on HPC?
In order to run klipReduce there are many dependencies that are required including but not limited to an up to date g++ compiler and libraries as described in the mxlib documentation. The HPC does not allow for easy installation and all dependencies must be compilled from source. Unfortunately the Boost and GSL libraries do not link correctly when compiled making mxlib virtually impossible to compile.

### Who is Jared Males?
[Jared Males](http://makana.as.arizona.edu/) is the client of the Findr Project. He is a very prolific scientist who received his Ph.D. in Astronomy at the University of Arizona after serving and receiving many accolades in the Navy Nuclear Power Program. Today he spends his days in front of a VisAO camera, the world's first diffraction-limited visible-wavelength camera on a large telescope, in hopes of finding a habitable planet.

### Who worked on this project?
The class of Applied Cyberinfrastructure Concepts fall 2015 of the University of Arizona, co-taught by [Nirav Merchant](http://www.bio5.org/about/scientists/nirav-merchant) and [Eric Lyons](https://cals.arizona.edu/spls/content/eric). Please refer to our [contributors](Contributors) page for more information on the distribution of the workload.

### What is the creative licensing on this project? Is it open source for me to use?
Yes, this project is under the [MIT License](https://github.com/acic2015/findr/commit/828070f70fe633e87ba5278786f59a467028d1f1) and is completely open-source and free to use by anybody. 

### It won't run on my cloud service, help.
If the cloud service you are running on is unable to install the dependencies as described in the mxlib installation documentation we have a docker solution to fit your needs! Follow [these instructions](https://github.com/acic2015/findr/wiki/Quick%20Start) to attach the docker image to run the findr package. 