Complete parameter list:

  -h, --help            show this help message and exit
  -i INFILE, --infile INFILE
                        Input file. Can change depending on the analysis run
  -f FASTAFILE, --fastafile FASTAFILE
                        Fasta file that contains the complete proteome
                        database.
  -l LISTFILE, --listfile LISTFILE
                        Complete list of proteins.
  -s1 SPECIES1, --species1 SPECIES1
                        Species tag needed to run the threshold calculation
  -s2 SPECIES2, --species2 SPECIES2
                        Species tag needed to run the threshold calculation
  -d OUTDIR, --outdir OUTDIR
                        basepath folder where the results will be stored
  --minSize MINSIZE     Minimum size a cluster needs to have to be considered.
                        Default is set to 5
  --maxSize MAXSIZE     Maximum size a cluster needs to have to be considered.
                        Default is set to 35
  --non_homologs NON_HOMOLOGS
                        Number of non-homologous genes needed to split a
                        cluster
  --threshold {2stdv,3stdv,1stdv,90percent,75percent}
                        Way to calculate the thresholds to accept a conserved
                        region as cluster
  --initial_files       Will prompt the program to create the initial files
  --get_pairwise_clusters
                        Main program in the genome walking - starts from pairs
                        files
  --filter_clusters     Will filter out identical clusters and name them all;
                        will also create the files needed to run the final
                        cluster comparison
  --cluster_comparison  Will compare clusters
  --cluster_families    Builds the cluster families
  --statistics          Will calculate statistics for each cluster family.
  --path_evolclust PATHEVOLCLUST
                        Path to the python program evolclust.py
  --path_mcl PATHMCL    Path to mcl
  --local               This will run the whole evolclust pipeline without
                        splitting it in steps. It is only recommended for
                        small datasets
