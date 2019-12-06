Data management
===============

The **Data management** tab comprises the starting point of the analysis. The
user is prompted to select one of the available experiments to analyze. The
selection process involves selecting a source (at present GEO, ENA but can be
for example the name of an institution) and a dataset from this source. After
selection, the dataset is loaded and some basic information about the dataset
are being displayed along with informative messages in case an error occurs.

![](https://drive.google.com/uc?id=1IWSAbizDhVtdnMR9pekaDnFMNzugv0Fd)

Data selector
-------------

The **Data selector** sub-menu displays a panel which allows the user to select
an input from one of the currently available sources. Each source is connected
to the datasets derived from this source and each dataset is connected to a
reference species genome which is always automatically selected based on the
dataset. The option to select a dataset based on the reference genome is not
provided at the moment.

Once the selection is made, the relevant short summary of the experiment will
appear below. Clicking on the title will redirect the user to the relevant
source page (if there one, currently with GEO or ENA this option exists) were
the analysis design and details are more thoroughly described.

The selected dataset is loaded by clicking the **Load selected data** button.
Loading the dataset allows for exclusion of specific samples per condition or
exclusion of all samples belonging to a single condition of the experiment. This
way, the user has the ability to create a fully customizable (and recoverable)
dataset.

After a dataset is loaded, the option to inspect its quality is enabled with
MultiQC. By clicking on **Dataset MultiQC,** a new window presenting an
aggregated analysis of all quality metrics for all samples of the dataset will
appear. The quality metrics have been constructed using the FastQC package and
viualized through the MultiQC package. This inspection can prove essential in
the selection or exclusion of samples to be included in the final dataset based
on specific properties the user might find significant.

When the dataset selections are made the user can hit the **Create dataset**
button to finalize the dataset to be analyzed/explored. This will "lock" the
sample options and all specific inclusions applied and will set the basis for
all subsequent analyses. The included samples of the final dataset will be
displayed in a table on the panel on the right named 'Current dataset'. After
this point, anytime users wanting to run a new analysis with a new dataset they
have to **Clear dataset** and start over again.

![](https://drive.google.com/uc?id=1Z1UcFwYCRlY6Jb8qb5I12Eq6loMRFwQJ)

Sessions
--------

Bookmark's purpose is quite straight-forward. It places a bookmark in every tab
and every visualization of the current status of SeqCVIBE, and allows for easy
restore to that checkpoint at anytime. In other words it generates a save
screenshot which can be loaded by any user of the group. At the end of the
analysis the user has to enter a name for the bookmark and click the 'Add
Bookmark' button. Then the bookmark will be added to the list of available
bookmarks and any user will have the ability to restore it to its current state
by clicking on the relevant URL. After the bookmarked state is fully loaded,
users can make additional changes and save the analysis on top of the previous
bookmark.

![](https://drive.google.com/uc?id=1LT-KRCDldNahzeKwy4RHeo40ETcVlmrh)