Expression viewer
=================

The expression viewer tab is a presentation of the features (genes/transcripts)
counts table, which is the backbone of a differential expression analysis in an
RNA-Seq experiment. The table demonstrates the expression measurements for the
input selection of genes or genomic regions. The number of tables to be
displayed depends on the number of experimental conditions of the dataset under
exploration. Therefore, if a dataset has two conditions, e.g. wild-type and
disease, the top table will display wild-type expressions, while the bottom
table, disease gene expressions.

The first column of the table is the name of the gene or the selected region,
the second is the mean (by default) averaged expression and the third is the
expression deviation between samples. Default deviation measure is the standard
deviation. If the experiment contains more than two conditions, an equivalent
number of additional tables will be displayed.

Known genes expression
----------------------

The first option of the ‘Expression viewer’ is the 'Known genes' tab. This will
allow the user to obtain a table measuring expression of a single gene, a custom
set of genes, or even all genes of the studied organism. The input genes can be
selected either from the given list of known gene names of the organism, or as a
custom gene name input, where every entry is separated by a new line. Finally,
there is also the choice of viewing expression for all genes, if the third
option is clicked.

![](https://drive.google.com/uc?id=1nhr77lZPXzNR3uvMgq5XuaerlgLhyGAz)

Expression calculator
---------------------

The expression calculator works the exact same way as the 'Known genes', the
only difference being that the user needs to give a pre-defined genomic region
as input. There are two ways this can be done. Either with the gene explorer or
the custom regions. Genomic regions given to the gene explorer will be used to
produce the expression tables in the first scenario. Alternatively, if the user
selects 'Custom regions' an input area will appear right below where they can
input the genomic coordinates they wish to inspect and click the 'Add' button.
All added entries will appear in the mini-table below. Hitting the **Engage**
button will generate the requested tables.

![](https://drive.google.com/uc?id=1tVWFvbhZyuBeTFBNzqJt51h1o6BYf6uj)

Expression settings
-------------------

There are a number of configurable parameters the user can tune to create a
desired output expression table. The first one has to do with how the RNA-Seq
expression will be measured. There are three available options:

-   Raw and DESeq normalized read counts. This is the raw number of gene/genomic
    area read counts in each sample and conditions

-   RPKM is the Reads per Kilobase per Million reads, a common abundance
    measurement in RNA-Seq

-   RPGM refers to the DESeq normalized read counts divided by the sum of exon
    lengths for each gene

The second option is a scaling setting for the expression measure. The user
gets to select between Natural and log2 scale. Log2 scale is usually
preferable as it models proportional changes rather than additive changes.
This is typically biologically more relevant. The next option is the
selection of the expression measure averaging method. Available options are
'Mean' and 'Median' Lastly, there is the expression deviation measure
selection. Here the user can select among three methods by which the
deviation of expression between the samples will be measured: Standard
deviation, Mean absolute deviation and Interquartile range.

Exporting table
---------------

The resulting table can be exported in different ways. Rows of the resulting
tables can be selected by clicking on them. Buttons below each table control
what the user can do with the selection. 'Clear selection' removes all selected
rows from the final selection. 'Invert selection' will include all non-selected
rows to the final selection. When selection set has been finalized the user can
click on **Export selection** to obtain a text tab-delimited file with all the
requested information. In any case, the option **Export all** allows the user to
export the whole dataset of gene expression. Exported tables and their settings
are unique per condition.
