# A Python API for childes-db

The `childespy` package allows you to access data in the childes-db from Python. This removes the need to write complex SQL queries in order to get the information you want from the database.

This package is a wrapper for the latest version of the `childesr` R package (https://github.com/langcog/childesr), so it requires the user to install R (>=3.6) on their machine. Instructions can be found here: https://www.r-project.org/.

`childesr` has R [package dependencies, listed here](https://github.com/langcog/childesr/blob/master/DESCRIPTION), which `childespy` will automatically install.

## Import with pip
This package is available through pip with `pip3 install childespy` and can be run with `import childespy`.

Pypi link: https://pypi.org/project/childespy/

## Data license and citation

`childespy` is the software; the data it retrieves are not ours to license. The transcripts come from [CHILDES and PhonBank](https://talkbank.org/childes/) and are licensed [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) under the [TalkBank ground rules](https://talkbank.org/0share/rules.html): non-commercial use, share-alike, attribution required. If you use the data, note the database version and cite the corpora you used, CHILDES (MacWhinney, 2000), and the childes-db paper (Sanchez, Meylan, et al., 2019), following the [TalkBank citation rules](https://talkbank.org/0share/citation.html). Full details are on the [childes-db site](https://langcog.github.io/childes-db-website/about.html#license-and-terms-of-use).

## Other relevant GitHub repositories:
* Website frontend: http://github.com/langcog/childes-db-website
* Interactive data visualizations: https://github.com/langcog/childes-db-shiny
