## Quick start

### Starting files

Evolclust needs to files to start: the fasta file that includes all the proteomes considered in the study and a file containing the protein families. The fasta file will include the proteins we want to compare with a formatted header. Each header needs to have a single code with the following format: SpeTAG_numContig_numProtein. Where numContig is a number representing each contig found in the genome and all proteins found in that contig have the same numContig. NumProtein represents the position of the protein within the contig, contiguous proteins will have contiguous numbers. Each numProtein needs to be unique. See the example:

\>ASPCL_1_01

[protein sequence]

\>ASPCL_1_02

[protein sequence]

\>ASPCL_2_03

[protein sequence]

\>ASPCL_2_04

[protein sequence]

\>ASPCL_3_05

[protein sequence]

The list of homologous protein families is a single file with a protein family in each line with the protein codes separated by a tab. Protein codes need to be formatted as detailed above. Example file can be seen in test_dataset.mcl

Evolclust has been designed to process the comparison of hundreds of genomes. In order to do that it separates the process in different steps. Some of those steps can be processed in a computation cluster to speed up the process. Still, for a small dataset evolclust can complete the process with a single command:

`python evolclust.py -i test_dataset.mcl -f test_dataset.fa -d evol_test --local`

For larger datasets this is the process that needs to be followed:

Considering that you have your homologous families are in the test_dataset.mcl file and that all the protein sequences are in a single file (test_dataset.fa), Evolclust can be run as follows:

`python evolclust.py -i test_dataset.mcl -d evol_test -f test_dataset.fa --initial_files`

Results will be found in evol_test and this folder name should be used throughout the analysis as each step will depend on previous steps.

For each pair of species included in your dataset perform:

`python -s1 species_code1 -s2 species_code2 --get_pairwise_clusters -d evol_test`

The list of all commands can be found in evol_test/jobs/jobs.step1.txt

Once all the processes have finished, run:

`python evolclust.py -d evol_test --filter_clusters`

This process required the presence of mcl in your computer. If mcl is not in your path, you will need to use the following option to say where it is: `--path_mcl`

And run all the jobs detailed in evol_test/jobs/jobs.step2.txt

`python evolclust.py -i evol_test/clusters_by_spe/spe1_00001 -d evol_test --cluster_comparison`

And once done join all results into a single file

`cat cluster_comparison/* >evol_test/all_cluster_comparisons.txt`

Then perform a mcl clustering on the all_cluster_comparisons.txt file. This will return a file similar to: out.cluster_mcl.mci.I20. Perform the last step:

`python evolclust.py -i evol_test1/out.cluster_mcl.mci.I20 -d evol_test1 --filter_cluster_families`