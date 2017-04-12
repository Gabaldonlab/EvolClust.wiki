# EvolClust - v1.0 (April 2017)

Marina Marcet-Houben (mmarcet@crg.es) and Toni Gabaldón (tgabaldon@crg.es)

EvolClust was designed in order to predict groups of genes that were conserved in terms of gene order across different species. We define a cluster as a group of homologous proteins that are found grouped together in at least two different genomes and is more conserved than what is expected for the pair of genomes. The order of the genes inside the cluster is not important, but no more than three consecutive, non-homologous proteins, can be found in any putative cluster. Pairwise clusters are grouped into multi-species families and a final filter is applied. 

The pipeline needs to be run in different steps, some of them unrelated to EvolClust. Due to the computation intensity of the process it is recommended that some steps are run in a computer cluster.

## Quick start

Starting from a mcl clustering result (test_dataset.mcl) done on your proteome database (test_dataset.fa), perform the following steps (results will be written in the folder evol_test):

`python evolclust.py -i test_dataset.mcl -d evol_test -f test_dataset.fa --initial_files`

For each pair of species included in your dataset perform:

`python evolclust.py -d evol_test -s1 spe1 -s2 spe2 --calculate_thresholds`

`python evolclust.py -d evol_test -s1 spe1 -s2 spe2 --get_pairwise_clusters`

The list of commands can be found in evol_test/jobs/jobs.step1.txt and jobs.step2.txt. Commands can be run together.

Once all the processed have finished, run:

`python evolclust.py -d evol_test --filter_clusters`

And run all the jobs detailed in evol_test/jobs/jobs.step3.txt

`python evolclust.py -i evol_test/clusters_by_spe/spe1_00001 -d evol_test --cluster_comparison`

And once done join all results into a single file

`cat cluster_comparison/* >evol_test/all_cluster_comparisons.txt`

For a small dataset you have the option of running this command only once:

`python evolclust.py -i evol_test/complete_cluster_list.txt -d evol_test --cluster_comparison`

`mv evol_test/cluster_comparison/complete_cluster_list.txt evol_test/all_cluster_comparisons.txt`

Then perform a mcl clustering on the all_cluster_comparisons.txt file. This will return a file similar to: out.cluster_mcl.mci.I20. Perform the last step:

`python evolclust.py -i evol_test1/out.cluster_mcl.mci.I20 -d evol_test1 --filter_cluster_families`