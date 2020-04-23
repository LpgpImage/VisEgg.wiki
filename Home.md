# Presentation
VisEgg is an automated measuring system that can both count the eggs and perform individual measurements of quality criteria (area, colour) and thus determine the individual variability of these traits. 

![principe visegg](https://user-images.githubusercontent.com/63782425/79479247-c7e72a80-800c-11ea-97f4-aee738e1e095.jpg)

Images of hydrated rainbow trout eggs (unfertilised or at the eyed stage) were obtained using a specific image capture system made up of widely available components (light pad table, digital reflex camera). An image processing algorithm was then developed and coded in the form of a VBA macro with Visilog® software. This software is able to detect and separate the eggs to enable entirely automated measurements of each egg (area, colour, etc.).

# Workflow
1. Image of 1 euro coin
1. Segmentation and measure of the coin for spatial calibration of the images
1. Choice of the eggs images directory
1. Segmentation of the black ring in the petri dishes
1. Mask the eggs by the image of the ring (fill as a disk)
1. Segmentation of the eggs (tresholding, watershed separation)
1. Mask of the R channel by all the eggs
1. Tresholding of the darker pixels of the eggs on the R channel
1. Classification of the eggs as normal or white based on a minimum of 40% of their pixel classify as dark previously
1. Measurement and exportation in a excel format file: name of the image (tracability), total number of eggs, mean eggs size, standard deviation, coefficient of variation, number of white eggs, percentage of white eggs, individual size (or diameter) in mm² of all the eggs.

# Notes
VisEgg has been initially developped as a VBA macrocommand working with the commercial software Visilog 7.3 (Thermo Fisher), unfortunately this software is no longer available in 2020 on the market.
An alternative based on a Fiji macro (free software) is under development.

# Publications using this tool:
1. Cardona, E., Bugeon, J., Segret, E., Bobe, J. 
[VisEgg: an automatic phenotyping tool to assess rainbow trout unfertilized egg viability](https://hal.archives-ouvertes.fr/hal-02282238)
2. Cardona, E., Bugeon, J., Guivarc'h, F., Goardon, L., Panserat, S., Labbé, L., Corraze, G., Skiba-Cassy, S., Bobe, J. (2019). [Positive impact of moderate food restriction on reproductive success of the rainbow trout Oncorhynchus mykiss](https://hal.archives-ouvertes.fr/hal-01974617) Aquaculture, 502, 280-288. , DOI : 10.1016/j.aquaculture.2018.12.057