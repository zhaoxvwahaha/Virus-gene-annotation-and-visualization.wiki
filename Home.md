Welcome to the Cenote-Taker3 wiki!

`mamba create -n ct3_env -c conda-forge -c bioconda cenote-taker3=3.3.2`

`conda activate ct3_env`

`get_ct3_dbs -o ct3_DBs --hmm T --hallmark_tax T --refseq_tax  T --mmseqs_cdd T --domain_list T` #下载库文件，较大，容易中断

`cenotetaker3 -c /home/zhaohailong/Cenote-Taker3/covid-seq/all.fa -r my_meta_ct3 -p T`

#别人用我的环境
`conda activate /home/zhaohailong/miniconda3/envs/ct3_env`


this script dir: /home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote
000000000000000000000000000000
000000000000000000000000000000
0000000000 ^^^^^^^^ 0000000000
0000000 ^^^^^^^^^^^^^^ 0000000
00000 ^^^^^ CENOTE ^^^^^ 00000
00000 ^^^^^ TAKER! ^^^^^ 00000
000000 ^^^^^^^^^^^^^^^^ 000000
0000000 ^^^^^^^^^^^^^^ 0000000
0000000000 ^^^^^^^^ 0000000000
000000000000000000000000000000
000000000000000000000000000000
FASTA checked.
my_meta_ct3
time update: configuring run directory  10-25-24---19:24:49
@@@@@@@@@@@@@@@@@@@@@@@@@
Your specified arguments:
Cenote-Taker version:              3.3.2
original contigs:                  Cenote-Taker3/covid-seq/all.fa
title of this run:                 my_meta_ct3
output directory:                  /home/zhaohailong/my_meta_ct3
Prune prophages?                   True
CPUs used for run:                 104
Annotation only?                   False
minimum circular contig length:    1000
minimum linear contig length:      1000
virus hallmark type(s) to count:   virion rdrp
min. viral hallmarks for linear:   1
min. viral hallmarks for circular: 1
Wrap contigs?                      True
HMM db version                     v3.1.1
ORF Caller:                        prodigal-gv
Cenote DBs directory:              /home/zhaohailong/ct3_DBs
Cenote scripts directory:          /home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote
Template file:                     /home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/dummy_template.sbt
read file(s):                      none
HHsuite tool:                      none
Taxonomy DB:                       ct3_hallmark.taxDB
Sequencing Technology:             Illumina
Max seq length to assess DTRs:     1000000
 
time update: running pyrodigal on all contigs  10-25-24---19:24:49
pyrodigal part finished in 0.31 seconds
time update: running pyhmmer on all ORFs  10-25-24---19:24:52
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of Virion_HMMs.h3m finished in 32.11 seconds
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of DNA_rep_HMMs.h3m finished in 2.37 seconds
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of RDRP_HMMs.h3m finished in 4.01 seconds
5 contigs with at least 1 virion rdrp hallmark genes found
grabbing contigs with minimum marker gene number 10-25-24---19:25:44
detecting DTRs and ITRs 10-25-24---19:25:44
rotating DTR contigs 10-25-24---19:25:45
forcing final ORF calls to be prodigal-gv
redoing ORF calls for each sequence 10-25-24---19:25:45
pyrodigal part finished in 0.21 seconds
time update: running pyhmmer hallmark dbs on final ORFs 10-25-24---19:25:46
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of Virion_HMMs.h3m finished in 29.82 seconds
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of DNA_rep_HMMs.h3m finished in 2.45 seconds
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of RDRP_HMMs.h3m finished in 3.86 seconds
time update: running pyhmmer additional annotation HMMs on final ORFs 10-25-24---19:26:29
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of Useful_Annotation_HMMs.h3m finished in 29.76 seconds
time update: running mmseqs2 against CDD with ORFs not annotated with HMMs 10-25-24---19:27:03
time update: assessing each gene on all contigs and scoring contigs for virusness  10-25-24---19:27:15
time update: pulling out virus parts of contigs >= 10 kb 10-25-24---19:27:23

time update: reconfiguring gene/contig coordinates after prune 10-25-24---19:27:24
time update: running pyhmmer on PHROGs HMMs on final ORFs 10-25-24---19:27:24
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float32'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:555: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  setattr(self, word, getattr(machar, word).flat[0])
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/numpy/_core/getlimits.py:89: UserWarning: The value of the smallest subnormal for <class 'numpy.float64'> type is zero.
  return self._float_to_str(self.smallest_subnormal)
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/pyhmmer_runner.py:65: DeprecationWarning: TopHits.query_name has been deprecated in v0.10.10 and will be removed in v0.11.0, use TopHits.query to access the properties of the original query object directly
  quer1 = model.query_name.decode()
pyhmmscan of phrogs_for_ct.h3m finished in 5.42 seconds
not running hhsearch/hhblits
time update: tRNAscan-SE on virus contigs 10-25-24---19:27:31
not mapping reads
time update: reassessing taxonomy on final virus seqs with mmseqs2 10-25-24---19:27:32
time update: Making genome map and sequin files 10-25-24---19:27:51
/home/zhaohailong/miniconda3/envs/ct3_env/lib/python3.12/site-packages/cenote/python_modules/make_sequin_tbls.py:233: SyntaxWarning: invalid escape sequence '\.'
  productstr = re.sub("\..*", "", row['evidence_description'])
time update: Making virus summary table 10-25-24---19:27:53

>>> 5 contigs over 1000 nt were searched and 5 viruses were detected and annotated.
>>> In all, 90% of virus genes were annotated with functional information.
>>> 5 contig(s) over 10kb went through pruning module and 5 were shortened by pruning.

Cenote-Taker finishing now 10-25-24---19:27:55
output: my_meta_ct3
This Cenote-Taker run finished in 0:03:10.120000
