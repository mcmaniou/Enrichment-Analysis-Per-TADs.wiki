The project consists of one main script:
- enrichmentAnalysis.R

and three additional scripts, that contain the functions called by the main script:
- goPathwayEnrich.R
- motifEnrich.R
- visualization.R

In order to run the project use the following command:

```
source("enrichmentAnalysis.R")
```

By default the project runs using the sample input provided in the [Datasets](Datasets) folder. If you want to change the input data, the path of the file must be provided in the ```enrichmentAnalysis.R``` script in the parameter ```filepath``` in line 56.

If you want to try different input data, the path of the file must be provided in the main script. Each input file must contain the following columns:
- tad_name: TAD that the event corresponds to
- chromosome_name: chromosome that the event corresponds to
- ID: unique event identifier
- start_position: start position of the event in the chromosome
- end_ position: end position of the event in the chromosome
- Gene_id: symbols of the genes the event corresponds to, multiple values are separated with "|"
- Gene_locus: functional genomic locations the event corresponds to, multiple values are separated with "|"
- diff: expressed differentiation between the two groups of the sample data for each event

It could also contain:
- extra columns with the sample data 
- extra columns with information of the statistical significance of the event 

An example of the input data is provided:
| tad_name | count | mean | FDR | chromosome_name | tad_start | tad_end | ID | start_position | end_position | Gene_id | Gene_locus | S10 | S11 | S2 | S5 | S7 | S12 | S9 | S1 | S6 | diff |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TAD107 | 289 | 14.61251498 | 0.0280158 | 1 | 86750000 | 87250000 | cg00295853 | 87245070 | 87245071 | NA | intergenic | 93.71384139 | 93.42244932 | 93.97443046 | 93.01940305 | 93.15966571 | 97.37355327 | 95.62086942 | 97.98664201 | 93.62151806 | 1.073501506 |
|TAD107 | 289 | 14.61251498 | 0.0280158 | 1 | 86750000 | 87250000 | cg00994394 | 86934606 | 86934607 | CLCA1 | transcript | 92.38667367 | 89.50392368 | 95.22734264 | 80.24889539 | 92.03805733 | 97.71302225 | 96.98258889 | 94.51910344 | 91.4530869 | 3.290292555 |
|TAD107 | 289 | 14.61251498 | 0.0280158 | 1 | 86750000 | 87250000 | cg01118679 | 87018134 | 87018135 | CLCA4 | intron | 91.74395101 | 55.01833196 | 91.16386297 | 75.98262048 | 87.78514064 | 84.4929937 | 43.79430985 | 86.78449623 | 87.45790522 | -16.30227196 |
|TAD107 | 289 | 14.61251498 | 0.0280158 | 1 | 86750000 | 87250000 | cg01712258 | 86819370 | 86819371 | ODF2L | intron | 93.6013646 | 67.43917611 | 96.91469866 | 93.22541856 | 92.76879044 | 95.9086395 | 93.18722646 | 98.4291557 | 93.33592272 | -4.775462931 |

The output graphs and csv files are stored in the [Outputs](Outputs) folder.The folder consists of three subfolders:
- GO EA Outputs (includes the folders GO enrich all and GO enrich per TAD, and each one of them includes the subfolders GO MF and GO BP)
- Motif EA Outputs
- Pathways EA Outputs (includes the folders Path enrich all and Path enrich per TAD)

Each one of them corresponds to the biological characteristic the input data was enriched with. The enrichment analysis focused on two different directions for each biological characteristic. The statistical significance of the enriched terms (enrich all folders) and the importance of the TADs as functional genomic regions (enrich per TAD folders). The results of each type of analysis were stored mainly into two csv files for each characteristic.The first one is grouped per the enriched term and en example is presented below:

| Term | TAD | P.value | P.adjust |
| --- | --- | --- | --- |
| ABC transporters | TAD2726\\|TAD2727 | 6.31521032101889e-09\\|9.723691144917e-05 | 1.89456309630567e-08\\|0.000116684293739004 |
| Pancreatic secretion | TAD107 | 3.74E-05 | 5.61E-05 |
| Renin secretion | TAD107 | 1.30E-05 | 2.60E-05 |
| Salivary secretion | TAD2130 | 0.00012399 | 0.00012399 |

And the second one is grouped per TAD:

| TAD | Term | P.value | P.adjust |
| --- | --- | --- | --- |
| TAD1916 | ABC transporters\\|Taste transduction | 0.0778524501891508\\|0.139171179564888 | 0.0934229402269809\\|0.139171179564888 |
| TAD2130 | Salivary secretion\\|Taste transduction | 0.000123989884158722\\|5.71267530160134e-23 | 0.000185984826238082\\|3.4276051809608e-22 |
| TAD2726 | ABC transporters | 6.32E-09 | 1.89E-08 |
| TAD2727 | ABC transporters | 9.72E-05 | 0.000185985 |

The main script has the following inputs: 
1. ```dbs```: vector with a list of the Enrichr libraries used for the enrichment analysis (default is the vector ```c("GO_Molecular_Function_2018", "GO_Biological_Process_2018", "KEGG_2019_Human")```, for the complete list of the Enrichr libraries type the command ```listEnrichrDbs()```) 
2. ```genes.cover```: vector with the number of genes covered by the Enrichr libraries, which are in the ```dbs``` (taking into account the chosen libraries, default is ```c(11459,14433,7802)```) 
3. ```dir_name``` : the name of the input data folder (default value is ```Datasets```)
4. ```output_folder``` : the name of the outputs folder (default value is ```Outputs```)
5. ```filepath```: the filepath of the input dataset
6. ```p.adjust.method```: the method used for adjustment of the p-values of the enrichment analysis (default value is ```"fdr"```, accepted values are ``` "holm", "hochberg", "hommel", "bonferroni", "BH", "BY", "fdr", "none"```)
7. ```cut.off```: the threshold of significant p-values (default value is ```0.05```)
8. ```min.genes```: the minimum number of genes in over-represented terms (default value is ```3```)
9. ```system```: the OS of the local machine (default value is ```"win"```)
