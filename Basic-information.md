# Basic information
## Cluster detection algorithm
The presence of a cluster is obtained using the algorithm detailed in figure 1. Starting from a pair of predicted homologs, which we will call seeds, we collect the list of proteins that are located in the same contig as each of the seeds. We then map which proteins are homologous to each other based on the mcl clustering. We the cut out the edges of the contigs until we find the first homologous protein. Then we take one of the contigs (contig1) and cut it by stretches of non-homologous proteins longer than three proteins. We keep the piece that contains the seed and then re-annotated the homologs in the homologous contig (contig2). Now we repeat the process starting from contig2. We repeat the process on alternating contigs until no more cuts can be done. If the remaining piece contains between 5 and 35 proteins we consider it is a gene cluster.


![Cluster search](https://github.com/Gabaldonlab/EvolClust/blob/master/raw/cluster_search.png)


**Figure 1**: _Schematic view on how homologous clusters are predicted starting from a pair of homologous proteins._

## Conservation score (CS)

In order to compare clusters across species we need a quantitative value that will allow us to know if a cluster is better conserved than another. The score will always be calculated only between a pair of clusters. This value increases with the number of homologous proteins shared between two clusters and is penalized by the number of non-homologous proteins included. Additionally, the score is normalized by the combined size of the clusters. Scores not always fall between 0 and 1, when this is the case, they are adjusted to these values.
 
`CS = (Homologous - Non-Homologous) / Cluster size`

Where:

`Homologous = H1*H1 + H2*H2`

`Non-Homologous = NH1*NH1 + NH2*NH2`

`Size = S1 * S2 * 2`

Where 1 and 2 stand for each cluster and H stands for homologous proteins, NH for non-homologous proteins and S for cluster size. For a more explicit example look at Figure 2:

![Score calculation](https://github.com/Gabaldonlab/EvolClust/blob/master/raw/figure2.png)

**Figure 2**: _Example of the score calculation between a pair of homologous clusters._


