
![logo](https://github.com/Gabaldonlab/EvolClust/blob/master/raw/evolclust_logo.small.png) (April 2017)

Marina Marcet-Houben (mmarcet@crg.es) and Toni Gabaldón (tgabaldon@crg.es)

EvolClust was designed in order to predict groups of genes that were conserved in terms of gene order across different species. We define a cluster as a group of homologous proteins that are found grouped together in at least two different genomes and is more conserved than what is expected for the pair of genomes. The order of the genes inside the cluster is not important, but no more than three consecutive, non-homologous proteins, can be found in any putative cluster. Pairwise clusters are grouped into multi-species families and a final filter is applied. 

Evolclust presents two different methods. The pairwise method is designed to predict clusters between a pair of genomes and includes the intial steps of blast search and clustering in the algorithm. The resulting data includes a list of clusters conserved between the two species.

The family method is designed to run for 3 or more species, the initial file is a list of homologous protein families. The result of the algorithm is a set of cluster families that group clusters from multiple species.