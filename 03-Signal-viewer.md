Signal viewer
=============

The Signal viewer allows for visual representation of one or more genomic
regions of interest with reference to normalized signal. There are two options
available, Gene Signal and Area Signal.

Gene signal
-----------

Gene signal plots the combined normalized signal of the selected gene(s)
features/conditions. The user can select plotting input between specific genes
by their name, or by a custom input genomic region. Furthermore, the user can
optionally change the upstream and downstream regions to be plotted, select the
different colours for each feature/condition of the experiment and finally,
select one method for the gene profile averaging among Mean, Median and Trimmed
mean. It the last case, the trimming fraction can also be provided.

By hitting the **Engage** button, the signal of all the selected genes and
custom areas will be calculated and averaged. Once calculations are complete the
plot will appear in the center of the tab. If there's more than one selection of
gene or custom region (or both) to be displayed, an equivalent number of plots
will be displayed in the same tab.

### Gene plotting

The user can request for one or more genes to be plotted by clicking on the
textbox below 'Plot data'. A drop-down menu of all known gene names of the
concerning experiment species will appear. The user can search for genes by
typing first letters. Alternatively, the user can always input the gene name
considered, however this is not advised due to the fact that gene name is case
sensitive. If the gene is selected successfully it will be displayed as a new
entry in the table below. There, its genomic coordinates will be also be
displayed.

![](https://drive.google.com/uc?id=1udmw8ekeehpzGj6tPaPsofR6zwyRu7GQ)

### Custom region plotting

Apart from plotting a specific gene region there is an option to plot the signal
over custom genomic areas of interest, by selecting the 'Custom' tab in the
'Plot data' panel. The user will be prompted to fill in the requested area
coordinates, like chromosome number, start-end position of the area and strand.
The given area should also be given a unique name to be separated from any other
regions that may be entered. The **Add** and **Remove** buttons below allow for
the addition of a new region to the table of regions to be plotted or the
removal of the selected ones.

![](https://drive.google.com/uc?id=1swNEz7zzqAgnDDgVQBDrDjeC-6N5gE0U)

![](https://drive.google.com/uc?id=1mk0Pv7jh3fdLJUpksHWZ2wW5842W0w5t)

Area signal
-----------

The Area signal works in a similar manner to the Gene signal tool. Its
difference lies in the display style of the results which is of a wider area
than what's just covered by the gene and resembles that of a genome browser. It
can also plot multiple genes in a region without separating the plots for every
region, like it happens with the Gene signal option, as long as they are in the
same chromosome.

![](https://drive.google.com/uc?id=1XRl87lqqg7E3NU8-rDok7cIZc-udR8Zc)

### Custom genomic area

Custom genomic area will visualize a chromosomal region of interest which is
provided by the user. By default, known genes overlapping the given area will be
automatically detected. However, if the user wants any specific regions of
interest to be also included to the automatic detection, along with the known
genes, the user will have to check the option ‘Include custom transcribed areas’
and provide the desired regions either by choosing to include the gene explorer
entries, or by manually inserting the custom regions.

### Around gene area

This option resembles the 'Gene signal' to a great extend as it plots the
requested genomic area that is centered around a specific gene of interest. The
gene can be selected from the drop-down menu right below, while the upstream and
downstream limits of the plot can be given from the 'Flanking' options bars

Plot options
------------

Plot options are to a large extend identical between Gene signal and Area signal
plotting. First option is the flanking region limits. Presets are 2000
base-pairs upstream and downstream the region of interest. Other plotting
options include selecting a color for every condition of the experiment and
finally, selecting a method to be used in the profile averaging of the area
to-be-plotted. These methods include Mean signal, Signal median and the trimmed
mean. In the latter case the user can select the fraction to be trimmed
manually. Here, it is worth noting that these options are relevant to their own
tab selection and are therefore separate between area and gene signal plotting.

Exporting plots
---------------

There are currently three ways a user can export a plot. The **Export ggplot2**
method exports a .rda file. This file can be loaded in R and allow amore
experienced user to further modify the exported visualization. Alternative
exporting options are in the **PNG** and **PDF** file formats. All exports are
stored by default in the system's dedicated 'Downloads' directory. These
exporting options are common across all other plot panels.
