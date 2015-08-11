# Four Thirds Paper

If you don't know what this even means, [read this Wikipedia Article first.](https://en.wikipedia.org/wiki/Non-line-of-sight_propagation) Basically, even super-high frequency (SHF) radio waves bend just a bit, such that a "straight line" over the surface of the Earth is really more like a straight line, _if_ the Earth's radius was about 4/3 as large as it really is.

You might also want to read NAVELEX 0101,112, from May 1972
as a useful extra study, found at [navy-radio.com](http://www.navy-radio.com),
[virhistory.com](http://www.virhistory.com/navy/manuals/shore-commsta.htm), and doubtlessly elsewhere.

I have added a variant of the script that allows users to include a straight-line elevation profile that will be plotted on the page in red, along with the option for labels identifying relevant locations along the profile.

The profile automatically adjusts its minimum elevation to be zero, so for those of you who live at 3000 meters elevation, your lowest profile elevation will still be zero meters.

## Variants in this Codebase 

There are two variants in the code: one that is fully generic and set for 200 km of total distance between points, and one that allows the user to build an elevation profile between two points in a straight line using GRASS GIS, and have that profile imposed on the graph paper.

# System Requirements


## Software

At a minimum you must have a PDF viewer. If you want to modify the graph paper, you will need the following:
* some version of a TeX distribution
* GNUPlot

If you want to build your own elevation profiles, you will need:
* GRASS GIS and all its software dependencies
* elevation data
* all of the above software


# Using the Code

More soon...
