The project consists of one main script:

- enrichmentAnalysis.R

and three additional scripts, that contain the functions called by the main script:

- goPathwayEnrich.R
- motifEnrich.R
- visualization.R

In order to run the project, using the sample input provided in the [Datasets](Datasets) folder, run the following command:

```
source("enrichmentAnalysis.R")
```

If you want to change the input data, the path of the file must be provided in the main script.

The output is stored in the [Outputs](Outputs) folder.

In the main script, the user can change the following parameters: 
1. The method used for adjustment of the p-values of the enrichment analysis ```p.adjust.method```
(default value is ```"fdr"```, accepted values are ``` "holm", "hochberg", "hommel", "bonferroni", "BH", "BY", "fdr", "none"```)
2. The threshold of significant p-values ```cut.off```
(default value is 0.05)
3. The minimum number of genes in over-represented terms ```min.genes```
(default value is ```3```)
4. The OS of the local machine ```system```
(default value is ```"win"```)