Welcome to the Cenote-Taker3 wiki!

`mamba create -n ct3_env -c conda-forge -c bioconda cenote-taker3=3.3.2`

`conda activate ct3_env`

`get_ct3_dbs -o ct3_DBs --hmm T --hallmark_tax T --refseq_tax  T --mmseqs_cdd T --domain_list T` #下载库文件，较大，容易中断

`cenotetaker3 -c my_metagenome_contigs.fna -r my_output_prefix -p F`