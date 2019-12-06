Overview
========

Analyzing and visualizing an RNA-Seq analysis entirely is quite a demanding
task. There is a wide range of tools required in the process of depicting all
the significant information produced by an experiment. In almost all cases they
have to be combined in a well-orchestrated way in order for a complete picture
to be drawn and a full image of the analysis to be delivered, as there is no
such thing as a 'swiss army knife' for this process.

Platform overview
-----------------

The data exploration platform is an R/Shiny tool that aggregates all the
analyses involved in an RNA-Seq experiment in a well-organized and clear manner.
The user can select an analysis from a variety of experimental designs derived
from two of the popular public dataset repositories, Gene Expression Omnibus
(GEO) and European Nucleotide Archive (ENA). These experiments cover areas like
profiling of genes involved in cancer or other neurological diseases, organ
evolution, stem cell expression signature profiling etc and have been selected
for the pilot deployment of the platform.

These analyses are fully configurable allowing the user to control parameters in
very simple steps, especially compared to the often confusing way a command line
tool works. In addition to that, all analyses are reproducible and can be easily
saved and restored from specific time points.

