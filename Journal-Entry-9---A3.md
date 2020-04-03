__TOC__


== Objective ==
#Choose an expression data set 
#Verify if the data set meets the requirements 

* Date started: 03/28/2020
* Date completed: 04/03/2020
* Time estimated: 18h
* Time taken: 18h

== Objective ==
* Brief Introduction of A2 (about the study and results)
* Normalize data from A1 
* Differential Gene expression analysis
* Rank the genes according to differential expression
* Threshold-over representation analysis
* Highlight dominant themes in top set of genes

== Progress ==
==== Brief introduction of A1 ====
* Look through A1 and the [[article | https://www.ncbi.nlm.nih.gov/pubmed/28652380]] again. 
* Results from A1: data collection, mapping, filtering, normalizing the data, and visualized the data using statistics models
* Load data from A1 to A2 notebook


==== Differential Gene expression ====
* Find the gene of interest
** Read the results from the article 
** [[CD8A | https://www.genecards.org/cgi-bin/carddisp.pl?gene=CD8A&keywords=cd8]] and [[CTLA-4 | https://www.genecards.org/cgi-bin/carddisp.pl?gene=CTLA4&keywords=ctla4]]: immune checkpoints proteins
** Get the t-test and take a look at the correlation between their expression in normal subtype and affected(IDC and DCIS subtypes)
* Filter and normalize data
** filtered out low count data and use log2 to normalize the data gathered from A1
* Create edgeR object (DGEList)
* Define model matrix 
** contrast table (normal subtypes vs DCIS and IDC subtypes)
** edgeR and Quasi liklihood method
* MA plot - Highlight genes of interest
* Calculate dispersion
* Calculate differential expression
* Find top hits
* Heatmap (normal/unaffected vs other affected)

==== Threshold-over representation analysis ====
* Install and reference [[gprofiler2 package | https://cran.r-project.org/web/packages/gprofiler2/gprofiler2.pdf]]
* Plot graphs and charts using methods in gprofiler2 R package
* The function "gostplot" allows user to retrieve the functional enrichment analysis of gene lists 
** if we set INTERACTIVE= TRUE, then the user can mouse over the graph to read all the details
** however, html does not seem to support this function


== Conclusion ==

== Notes ==

