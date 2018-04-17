Welcome to the Measuring_Images wiki!

Before we can do a bundle adjustment on a control network and its images, we must first create a control network. In this document, we describe this as "measuring" data. Often this will be measuring images, but we want to make this generic enough that we also talk about measuring LiDAR and RADAR and data from sensors that are do necessarily traditionally create "images." 

This project will begin with defining the problem rather than writing software. We recognize that there are multiple tools available that provide some portion of the solution to this problem. ISIS3 (https://github.com/USGS-Astrogeology/ISIS3) provides some tools for creating or automatically finding measurements, editing measurements, editing control networks, etc. Autocnet (https://github.com/USGS-Astrogeology/autocnet) provides libraries for finding match points and taking measures between images. There are a number of other tools that can contribute to solving the problem.

Several issues currently exist with creating a good set of measurements of data to be used in creating a control network:

* Finding the right places on an image set to make measurements.
* Intelligently creating match points, match features, and etc., on a data set based on the characteristics of that data set.
* Iterating over several possible solutions to measurements of a data set.
* Iterating over several possible bundle adjustments of a data set. -- This is partly a different problem, but in order to know how "healthy" our control network is, we have to be able to run preliminary bundle adjustments of the network.
* Understanding the "health" of the existing control network.
* Easy manipulation of subsets of an existing control network.
