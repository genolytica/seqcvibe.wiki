Analysis
========

The analysis tab offers a toolkit for real-time analysis and visualization of an
RNA-Seq data dataset. The four tools for analysis, visualization and exploration
provided currently include Differential expression, Clustering analysis,
Correlation analysis and Multidimensional scaling/Principal Component Analysis
(MDS/PCA).

Differential Expression analysis
--------------------------------

In the Differential expression tab the normalized read count data are used to
perform statistical analysis to discover statistically significant changes in
the abundance of expression levels between experimental groups. For example, in
a typical experiment statistical testing would be used to decide whether, for a
given gene, an observed difference in read counts is significant, that is,
whether it is greater than what would be expected just due to natural random
variation.

![](https://drive.google.com/uc?id=1In4KRA_1Vp9FFIrceRye3283k0xPK8SG)

### Pipeline settings

General settings of the analysis include the following:

-   The analysis pipeline that will be used. This only changes the tool that
    runs the analysis, which means there is a slight differentiation in the
    algorithm. Three widely used and fast enough for real-time analysis tools
    are included in the available options: DESeq, edgeR and voom.

-   The condition of the experiment that will be used as control for the
    analysis. This can be selected from a drop-down menu.

-   The multiple testing correction method, applied to correct p-values for
    multiple statistical testing.

-   When the selected filters (next tab) will be applied to the results (before
    or after the normalization process).

-   The inclusion of the custom regions from the expression calculator to the
    analysis results. If the tick box is clicked the results will include
    expression measurements for the custom regions.

Filtering settings, on the tab on the right will be applied to the analysis
after it is complete, or beforehand, depending on the user's choice in the
General settings tab. Basic gene filter options include:

-   Mean/Median expression, quantile and known genes. If quantile gene filter is
    selected user will be prompted to fill in the desired percentile which will
    be used to filter genes.

-   'Known genes', where a drop-down list will appear where the user can select
    a set of genes whose expression will be averaged and used as a filtering
    cutoff (e.g. a set of genes known not to be expressed in the experimental
    setting investigated and used as noise estimation).

-   Filtering a gene by its length in base-pairs .

-   Filtering a gene based on its biotype.

![](https://drive.google.com/uc?id=1Y5Qcug7t1gefP3XBRNT8_QOTd8Xv-O1k)

### Results table

When the analysis is complete a Mean-Difference (or MA) plot will appear in the
central panel of the differential expression analysis tab along with the results
table right below. The table contains four tabs:

-   Summary, which contains basic annotation elements and summary outcomes of
    the analysis for each gene. It consists of the following columns: gene name,
    the p-value of the findings for that gene, the false discovery rate, the
    expression ratio between different conditions of the experiment and lastly
    the mean and standard deviation counts for each condition.

-   Annotation, which provides a table with the genomic coordinates of each
    differentially expressed gene, several annotation elements and its biotype.

-   Flags, which contains 0 or 1 depending on whether the gene has passed a
    specific filter or not (filter flag names in columns).

-   The last tab provides the option of combining all the aforementioned tables
    in one. Results table can be further configured with the 'Results table
    settings' panel. The user can control which significant gene hits will show
    up by choosing a threshold for one of the following measures: p-value, FDR
    or fold change. Post analysis filtering is available on the 'Filters' tab
    which is next. A mix of gene name, chromosome and biotype filters can be
    applied to further narrow down the results to something more meaningful to
    the user. Scale tab will allow for configuration of the measures used in the
    results table. By default, summary value components will be the gene counts,
    however RPKM and RPGM are also available. Similarly, the user might switch
    between natural and log2 count for the differential expression ratio, mean
    or median for averaging and standard deviations, median absolute deviation
    or interquartile range for intra-sample deviation. The table can be fully or
    selectively exported, just like with the Expression viewer table.

### Plot options

The resulting MA plot will appear after the analysis is complete. If real time
table update is ticked, selecting an area of the plot will filter the results
table only to the genes of interest contained in that area. By default gray
spots indicate a gene that is not differentially expressed, red ones indicate an
up-regulated gene while green dots indicate downregulated genes. Coloring
options are available for all three categories in the 'Plot colors' panel.

Clustering analysis
-------------------

Clustering analysis is a non-supervised classification algorithm that aims to
group the set of samples included in the final dataset in order to create a set
of sample objects where each are similar within the same cluster and dissimilar
to samples in other clusters. It helps visualizing the intra-sample diversity of
the datasets and helps determine if each of the experiment conditions are
separated in well-differentiated categories. Clustering settings allow for the
customization of the resulting heatmap.

![](https://drive.google.com/uc?id=1sMo1jXz_w2A-SBb-rTbjeekr0SGaCxhg)

### Gene settings

The gene settings tab allows the user to control which genes will be used to
produce the heatmap. They can either be custom genes/regions or a specified gene
list or just the genes that were found to be differentially expressed (if a
differential expression analysis has already ran). Next option is the clustering
variable selection. The user has to choose one of the available variables that
will be used to define the clusters of the analysis. An expression measurement
option is also available here, allowing for normalized counts, RPKM, RPGM
measure in natural or log2 expression to be used for clustering.

### Heatmap settings

Heatmap settings determine the mathematical parameters of the visualization. The
first choice defines the metric that will be used to define the clusters
distance. Default option is the Euclidean distance. Right below the user gets to
select the linkage function that will be used to provide the relevant dendrogram
of the resulting clusters. The default here is Average linkage. The clustering
dimensions can also be modified right below along with the heatmap colors.

Correlation analysis
--------------------

Correlation analysis will give an insight on how strong the relation is between
samples included in the dataset in terms of their specific gene expression
measurements or between gene expression levels among samples.

![](https://drive.google.com/uc?id=1z8OBp9G-nO3QVMTbJIaKWopF5kJ-iA0q)

### Settings

There are several options to tune correlation analysis.

-   Set of expressed genes will be used to calculate the correlation metric. The
    user can select all genes with non-zero counts, which is usually not
    feasible due to the large number of genes that will delay the calculations
    significantly, all expressed genes, which requires a differential expression
    analysis to have already run, a custom gene list, or a custom selection of
    genes from the available drop-down box.

-   Expression measurement settings will affect how the counts will be measured
    in the 'Data matrix' table below the correlation plot (see additional
    matrices).

-   Correlation settings will determine the type of the expression correlation.
    'Sample-wise' will correlate all samples based on their overall gene
    expression levels, 'Gene-wise' will correlate all genes given in the input
    list provided and 'Reference gene-wise' will calculate the correlation based
    on a given reference gene of interest.

-   The correlation method can be selected next and can either be Pearson's or
    Spearman's.

-   The colors for the resulting correlation heatmap selection panel.

Plots can be exported in PNG or PDF format.

### Additional matrices

Right under the main correlation plot three additional supporting visualizations
will be displayed after a successfully complete correlation analysis. From left
to right there's the MDS plot giving a quick look on how well differentiated the
samples are based on the genes selected for correlation. The middle table is the
correlation matrix which shows the relevant correlation measures for the
selected samples. The last table is more of a supporting data matrix which
demonstrates the gene expression measures for the selected genes.

![](https://drive.google.com/uc?id=1UVkiUyiEfCdUxQXJ4_iXs4rlMjJs0PzO)

MDS/PCA Analysis
----------------

The goal of MDS Analysis is to detect meaningful underlying dimensions that
allow the user to explain observed similarities or dissimilarities (distances)
between the investigated samples. Principal component analysis (PCA) is one of
the commonly used statistical technique for finding patterns in data of high
dimensions and expressing the data in such a way as to highlight their
similarities and differences.

![](https://drive.google.com/uc?id=1Gv43ua4H5boTgBMbgYyNiLGLCisfvjc0)

### Settings

Gene settings here, as in previous analysis tabs, are related to gene set
selection and what expression measure and scale will be used for determining the
intra-sample distances and patterns. 'MDS/PCA' tab sets the variance projection
method that will be used between the two. Based on this selection, the relevant
settings will appear right below. MDS settings allow for the selection of the
(dis)similarity metric and the number of dimensions to be included. PCA settings
allow selecting whether to scale the values or center them. Apart from PNG or
PDF, the resulting plots can be exported as R objects as well.

![](https://drive.google.com/uc?id=1KRhj-gMWfXIIYmQjXeqELX6LV1b5czLu)

Coordinate plotting
-------------------

Coordinate plotting sets which two principal components or coordinates will be
used in the plot and in which axis. Additional settings further down enable
point names in the resulting plot or highlighting of any set of genes that might
be of interest.

![](https://drive.google.com/uc?id=1Rmcjt-lhDRb4xIM5VBLUxPkXUPu5Ldbo)