You can clone the project in your local machine for develpoment and testing purposes using git:

```
git clone https://github.com/mcmaniou/enrichment-analysis-perTADs
```

### Prerequisites

In order to get the project up and running you need to make sure the following packages are installed in your local machine:

```
install.packages(c("tidyverse","ggplot2","data.table","dplyr","tidyr","ggseqlogo","seqinr","httr","jsonlite","xml2","enrichR","stats","purrr","igraph","ggraph","hrbrthemes","extrafont","gridExtra","ggpubr"))

devtools::install_github("nikopech/saveImageHigh")
```

If you install the "extrafont" package make sure to download the fonts with the following command. It only needs to be done once.

```
font_import() 
```

And from Bioconductor:

```
BiocManager::install(c("KEGGREST","pathview","PWMEnrich","PWMEnrich.Hsapiens.background"))
```