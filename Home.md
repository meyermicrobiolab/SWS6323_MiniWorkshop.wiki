# Welcome to the SWS6323_MiniWorkshop wiki! 

Here is our schedule of activities:

## Day 1 - Setup

To follow along on the practice examples, you will need to install R and R studio. R is a programming environment and R Studio is a GUI (graphic user interface) to make working with R easier. R is available from [CRAN](https://cran.r-project.org/). Download the version for your operating system (pc or mac) and double-click the downloaded program to install it on your local computer. After R is installed you can download RStudio [here](https://posit.co/download/rstudio-desktop/). Again, pick the version for your operating system, download the installer, and open the installer to put RStudio on your local computer. 

Once you have R and R studio installed, you will need to install several packages for R.

First, you will need to install **devtools**. Using the tools tab in RStudio, open the "Install packages" option. When the new window opens, make sure "Install dependencies" is checked (this will install additional packages required to run the specific package being installed). Type "devtools" into the "Package" blank and click "Install." 

Next you will need to install **BiocManager** (aka Bioconductor) from the RStudio tools tab. Type "BiocManager" into the "Package" blank and click "Install." Check the box to install dependencies.

Once you have devtools and bioconductor installed, you will need to install programs from the R studio console window using the following commands. Be sure to install ALDEx and CoDaSeq in the order listed below.

```
if (!require("BiocManager", quietly = TRUE))
    install.packages("BiocManager")

BiocManager::install("ALDEx2")
```


CoDaSeq is having issues....

```
devtools::install_github('ggloor/CoDaSeq/CoDaSeq')
```

```
BiocManager::install("dada2")
BiocManager::install("ShortRead")
BiocManager::install("phyloseq")
```

From the RStudio Tools tab, also install the following libraries:
ggplot2
vegan


Depending on how much time we have left, we will talk about Rmarkdown versus R scripts, setting up working directory, and introduction to Github desktop.



## Day 2 - ASV tables, bar charts, and bubble plots



## Day 3 - Ordination and PERMANOVA



## Day 4 - linear mixed effects and dispersion of beta diversity



## Day 5 - Correlation of microbial communities with continuous variables
