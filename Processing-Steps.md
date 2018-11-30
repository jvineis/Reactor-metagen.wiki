### Software and versions used in this analysis
megahit v1.0.6

### Project Description
### DNA extraction
### Library Preparation and Sequencing
### DNA quality filtering
### Assembly - run on the servers at the Marine Biological Laboratory on a machine with 1TB memory
    module load megahit/1.0.6
    megahit -r 1DPRE-ABM15_MERGED,2MPRE_ABM17_MERGED,3SPRE-ABM25_MERGED,N2DPOST-ABM12_MERGED,N3MPOST-ABM20_MERGED,S1SPOST-ABM6_MERGED,S3DPOST_ABM24_MERGED,1MPRE-ABM14_MERGED,2SPRE-ABM16_MERGED,N1DPOST-ABM3both_MERGED,N2MPOST-ABM11_MERGED,N3SPOST-ABM19_MERGED,S2DPOST-ABM9_MERGED,S3MPOST-ABM23_MERGED,1SPRE_ABM13_MERGED,3DPRE_ABM27_MERGED,N1MPOST-ABM2_MERGED,N2SPOST-ABM10_MERGED,S1DPOST-ABM8_MERGED,S2MPOST_ABM5_MERGED,S3SPOST-ABM22_MERGED,2DPRE_ABM18_MERGED,3MPRE-ABM26_MERGED,N1SPOST-ABM1_MERGED,N3DPOST_ABM21_MERGED,S1MPOST-ABM7_MERGED,S2SPOST-ABM4_MERGED -o ABM-full-assembly
    
### Mapping
    
### Anvio database creation, COGs, ...
### Binning
### CheckM analysis of Bins
    create a directory that contains all of the fasta files of each bin created in ANVIO.
    checkm tree --nt all_genomes/ all_genomes_checkm -x fa
    checkm tree_qa all_genomes_checkm -o 2 -f all_genomes_summary.txt --tab_table
    checkm tree_qa all_genomes_checkm -o 4 -f all_genomes_genome_tree.tre
    checkm lineage_set all_genomes_checkm all_genomes_markers
    checkm analyze all_genomes_markers all_genomes all_genomes_analyze -t 10 -x fa
    checkm qa all_genomes_markers all_genomes_analyze


