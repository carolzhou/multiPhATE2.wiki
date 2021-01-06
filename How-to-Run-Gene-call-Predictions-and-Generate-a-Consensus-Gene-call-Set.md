How to run gene-call predictions and generate a consensus gene-call set. This use case will explore protein-gene prediction using three gene callers, yielding a number of output files of interest. Set your configuration parameters as follows:

Genome List:
Genome 1
genome_file=‘Eb_P2.fasta’
genome_type=‘phage’
genome_species=‘Eb_P2_phage’
genome_name=‘Eb_P2’
output_subdir=‘Eb_P2/
Genome 2 
genome_file=‘Eb_WPhi.fasta’
genome_type=‘phage’
genome_species=‘Eb_WPhi_phage’
genome_name=‘Eb_WPhi’
output_subdir=‘Eb_WPhi/
Genome 3 
genome_file=‘Ec_pro483.fasta’
genome_type=‘phage’
genome_species=‘Ec_pro483_phage’
genome_name=‘Eb_pro483’
output_subdir=‘Eb_pro483/
END of list

check_databases=‘false’

phanotate_calls=‘true’
prodigal_calls=‘true’
glimmer_calls=‘true’
primary_calls=‘prodigal’

translate_only=‘true’

The PipelineOutput/ directory should contain the following directories and files:

Eb_P2
Eb_WPhi
Ec_pro483
phate_runPipeline.log
phate_runPipeline.out

In each genome’s PipelineOutput/ subdirectory, you should find many intermediate and final results files. The following results files are of particular interest:

# Final gene-caller outputs converted to multiPhATE2’s cgc format:
glimmer.cgc
phanotate.cgc
Prodigal.cgc

# Computed gene-call sets
commoncore.cgc
consensus.cgc
superset.cgc

# Results from compare across the three gene callers
CGC_results.txt

# Predicted gene and protein fasta files, based on primary_calls parameter
genes.fnt
proteins.faa


Let’s examine some of these files in detail.  Here is a segment of the commoncore.cgc file:

# Common-core gene calls, identical among gene callers
Gene No.        Strand  LeftEnd RightEnd        Length  Contig  Callers
1       -       187     1221    1035    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      All_callers
2       +       4080    5153    1074    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      All_callers
3       +       5157    5900    744     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      All_callers
 
The commoncore.cgc file lists gene calls that are equivalent among all gene callers. Equivalency is defined as calls that have the same stop codon, meaning that alternate start codons do not disqualify equivalency. Each gene call listed in this file is defined as the longest of the equivalent gene calls.

Now let’s examine the consensus file, consensus.cgc:

# Consensus gene calls, stop codon in agreement among all gene callers
# Start codons are reported as that which yield the longest gene
Gene No.        Strand  LeftEnd RightEnd        Length  Contig  Callers
1       +       1       141     141     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      prodigal
2       -       187     1221    1035    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      glimmer_phanotate_prodigal
…
23      +       15276   15365   90      Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      phanotate
24      +       15455   15559   105     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      phanotate
25      -       15474   15587   114     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      glimmer
…
35      +       22791   23954   1164    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      glimmer_phanotate_prodigal
36      +       24000   24254   255     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      phanotate_prodigal
37      -       24335   24445   111     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      phanotate
 
The consensus.cgc file comprises a non-redundant list of gene calls from all callers, each tagged with the callers that were in agreement (ie, that had consensus based on equivalency). Equivalency depends on the stop codons being identical, with possible differences in the start codons.

The superset.cgc file comprises a non-redundant list of all non-identical gene calls predicted by all gene callers. Both start and stop codons must be identical among gene calls:

# Superset gene calls, corresponding to cgc.gff
Gene No.        Strand  LeftEnd RightEnd        Length  Contig  Callers
1       +       1       141     141     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      prodigal
2       -       187     1221    1035    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      all callers
3       -       1221    2993    1773    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      phanotate_prodigal
4       -       1221    3023    1803    Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      glimmer
5       +       3101    4021    921     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      glimmer_phanotate
6       +       3167    4021    855     Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome      prodigal
 
Finally, the CGC_results.txt file is a tab-delimited comparison among all gene calls. This file can be imported into a spreadsheet program for easy viewing of the similarities and differences among the results of the gene callers. In addition, statistics are provided regarding the gene-call comparisons. 

<insert figure>

The Gene-Call Table comprises a side-by-side listing of the gene calls from each of the gene callers. The above table lists for genome Eb_P2 a portion of the glimmer, phanotate, and prodigal (in alphabetical order) gene calls. 

Scrolling down in the CGC_results.txt file, we find a summary of the numbers of gene calls and average lengths of gene calls per gene caller. 

<insert figure>

The Gene-Call Scores table provides crude scores that indicate how well a given gene-call agreed with that of the other gene callers.

<insert figure>

And finally, gene-call consensus scores provide an indication regarding how well each gene caller’s results were in agreement with the other gene callers. It is typical that phanotate’s consensus score is lower than those of other gene callers, since phanotate tends to make more gene calls for shorter genes not predicted by other callers.

<insert figure>

The gene.fnt and protein.faa files contain the gene and protein fasta sequences for the gene call set that was specified in the user’s configuration file by the primary_calls parameter. In our current example, the fasta headers look like this:

>Eb_P2_NC_001895_1_Enterobacteria_phage_P2__complete_genome_prodigal_27_geneCall, where “prodigal” is the gene caller or set name, and ‘27’ is the gene call number.





