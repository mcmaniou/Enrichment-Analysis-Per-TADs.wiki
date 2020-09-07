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

If you want to change the input data, the path of the file must be provided in the main script. Each input file must contain the foLlowing columns:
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
```
tad_name	count	mean	FDR	chromosome_name	tad_start	tad_end	ID	start_position	end_position	Gene_id	Gene_locus	S10	S11	S2	S5	S7	S12	S9	S1	S6	diff
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg00295853	87245070	87245071	<NA>	intergenic	93.71384139	93.42244932	93.97443046	93.01940305	93.15966571	97.37355327	95.62086942	97.98664201	93.62151806	1.073501506
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg00994394	86934606	86934607	CLCA1|CLCA1|CLCA1	transcript|exon|fiveUTR	92.38667367	89.50392368	95.22734264	80.24889539	92.03805733	97.71302225	96.98258889	94.51910344	91.4530869	3.290292555
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg01118679	87018134	87018135	CLCA4|CLCA4	transcript|intron	91.74395101	55.01833196	91.16386297	75.98262048	87.78514064	84.4929937	43.79430985	86.78449623	87.45790522	-16.30227196
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg01712258	86819370	86819371	ODF2L|ODF2L	transcript|intron	93.6013646	67.43917611	96.91469866	93.22541856	92.76879044	95.9086395	93.18722646	98.4291557	93.33592272	-4.775462931
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg01769468	86888584	86888585	<NA>	intergenic	51.85825808	5.931238122	78.17463087	9.692719199	79.66075854	42.88834527	63.50213202	84.38522308	54.41850477	10.29458885
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg01906994	86863323	86863324	<NA>	intergenic	91.50707172	90.53246805	91.07388789	88.16514461	85.42469299	96.62309739	92.40916189	95.49864349	87.91231639	2.452075712
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg02773758	87170950	87170951	SH3GLB1|SH3GLB1	transcript|intron	4.885222091	6.197083674	5.014099729	3.545879172	7.363594342	1.823309386	7.702071568	3.660543654	3.107317891	1.49838508
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg04896168	86968542	86968543	<NA>	intergenic	9.905865551	74.30549245	58.82714351	27.17496809	88.71553493	25.95839493	42.39181497	23.7759116	70.83366399	5.307405134
TAD107	289	14.61251498	0.0280158	1	86750000	87250000	cg06785712	86888623	86888624	<NA>	intergenic	83.96986172	77.28932781	81.52513067	84.21660331	87.13095864	89.04049573	90.26725459	89.34247422	85.76845258	-1.419227575

```

The output graphs and csv files are stored in the [Outputs](Outputs) folder.
The folder consists of three sub-folders:
1. GO EA Outputs
2. Motif EA Outputs
3. Pathways EA Outputs
Each one of them corresponds to the biological characteristic the input data was enriched with.

In the main script, the user can change the following parameters: 
1. The method used for adjustment of the p-values of the enrichment analysis ```p.adjust.method```
(default value is ```"fdr"```, accepted values are ``` "holm", "hochberg", "hommel", "bonferroni", "BH", "BY", "fdr", "none"```)
2. The threshold of significant p-values ```cut.off```
(default value is 0.05)
3. The minimum number of genes in over-represented terms ```min.genes```
(default value is ```3```)
4. The OS of the local machine ```system```
(default value is ```"win"```)

The full lis