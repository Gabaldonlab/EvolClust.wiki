## Quick start

### Quick start Evolclust pairwise method

The pairwise analysis starts from two fasta files, one belonging to each of the proteomes we want to compare and properly formatted. Each header will have a single code with the following format: SpeTAG_numContig_numProtein. Where numContig is a number representing each contig found in the genome and all proteins found in that contig have the same numContig. NumProtein represents the position of the protein within the contig, contiguous proteins will have contiguous numbers. Each numProtein needs to be unique. See the example:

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

To run the program you just need to type:

`python evolclust_pairwise.py -f1 fastaFile1 -f2 fastaFile2 -d outDirName`

Where the fasta files are the formatted proteome files and the -d indicates the name of the folder where the results will be stored. As the program will run a blast search you may also want to use a larger number of processors (--threads).

### Quick start Evolclust family method

The input of the Evolclust family method is a list of homologous protein families: a single file with a protein family in each line with the protein codes separated by a tab. Protein codes need to be formated as detailted above. Example file can be seen in test_dataset.mcl

Evolclust is designed to be able to run on hundreds of genomes and therefore the process is divided in different steps so that they can be launched into a computation cluster. Below we detail the pipeline that needs to be followed to obtain the cluster families.

Considering that you have your homologous families are in the test_dataset.mcl file and that all the protein sequences are in a single file (test_dataset.fa), Evolclust can be run as follows:

`python evolclust.py -i test_dataset.mcl -d evol_test -f test_dataset.fa --initial_files`

Results will be found in evol_test and this folder name should be used throughout the analysis as each step will depend on previous steps.

For each pair of species included in your dataset perform:

`python evolclust.py -d evol_test -s1 spe1 -s2 spe2 --calculate_thresholds`

`python evolclust.py -d evol_test -s1 spe1 -s2 spe2 --get_pairwise_clusters`

The list of commands can be found in evol_test/jobs/jobs.step1.txt and jobs.step2.txt. Commands can be run together (evol_test/jobs/jobs.step1_2.txt).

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