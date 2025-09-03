
[![PyPI](https://img.shields.io/badge/Install%20with-PyPI-blue)](https://pypi.org/project/chewBBACA/#description)
[![Bioconda](https://img.shields.io/badge/Install%20with-bioconda-green)](https://anaconda.org/bioconda/chewbbaca)
[![Conda](https://img.shields.io/conda/dn/bioconda/chewbbaca?color=green)](https://anaconda.org/bioconda/chewbbaca)
[![chewBBACA](https://github.com/B-UMMI/chewBBACA/workflows/chewbbaca/badge.svg)](https://github.com/B-UMMI/chewBBACA/actions?query=workflow%3Achewbbaca)
[![Documentation Status](https://readthedocs.org/projects/chewbbaca/badge/?version=latest)](https://chewbbaca.readthedocs.io/en/latest/?badge=latest)
[![License: GPL v3](https://img.shields.io/github/license/B-UMMI/chewBBACA)](https://www.gnu.org/licenses/gpl-3.0)
[![DOI:10.1099/mgen.0.000166](https://img.shields.io/badge/DOI-10.1099%2Fmgen.0.000166-blue)](http://mgen.microbiologyresearch.org/content/journal/mgen/10.1099/mgen.0.000166)

# chewBBACA_fbi
## SSI FoodBourne Infections (FBI) repo with [bifrost_chewbbaca](https://github.com/ssi-dk/bifrost_chewbbaca) related changes 
* fo.move_file(results['invalid_alleles'][0], output_directory) -> TypeError: 'NoneType' object is not subscriptable
* for self_scores of Nonetype returns no binary self_scores. If binary self_scores exist and no new novel alleles are to be added, the existing self_score remains unchanged and not overwritten.
* Added both the fbi_allelecaller (`AlleleCall`) and kept the original chewbbaca allele caller (`AlleleCallOrig`) without any changes to fit with the github [chewBBACA](https://github.com/B-UMMI/chewBBACA/)
* added arguments to the fbi allelecaller to represent the `BLAST max target seqs`, `BLAST max hsps`, `BLAST evalue` 
* changed the `run_blast` function in blast_wrapper.py and changed all functions related to that! While keeping an original copy of the changed functions to fit with `AlleleCallOrig`, e.g. `run_blast_orig`.
* added cleanup of selfscore files, if it exist and are "corrupted" containing `None` value, it will automatically be removed.

### Example of run on ugerm
```
srun -J chewbbaca_test -c 12 --mem=15G --time=00:30:00 -p surveillance ./chewBBACA.py AlleleCall -i /users/data/Projects/FBI_ekstern_data/proj/salmonella/events/25-00063/blast_gene_call/ -g /users/data/Projects/FBI_SOFI/proj/chewBBACA/Resources/dbs_chewBBACA_3/test_enterobase_Salmonella_cgMLSTv2_230207_chewBBACA3.4.0_sizefilter40_st_05p/ -o /dpssi/home/henras/ChewieTest/fbi/ --cpu 6 --cds

srun -J chewbbaca_test -c 12 --mem=15G --time=00:30:00 -p surveillance CHEWBBACA/chewBBACA.py AlleleCall -i /users/data/Projects/FBI_SOFI/proj/chewBBACA/Analysis/test_SOFI_ugerm_chew_20250630/test_1_sample/blast_gene_call/ -g /users/data/Projects/FBI_SOFI/proj/chewBBACA/Resources/dbs_chewBBACA_3/test_enterobase_Salmonella_cgMLSTv2_230207_chewBBACA3.4.0_sizefilter40_st_05p/ -o /dpssi/home/henras/ChewieTest/fbi/ --cpu 6 --cds --blast-max-target-seqs 2000 --blast-max-hsps 2 --blast-evalue 0.05

srun -J chewbbaca_test -c 12 --mem=15G --time=00:30:00 -p surveillance ./chewBBACA.py AlleleCallOrig -i /users/data/Projects/FBI_ekstern_data/proj/salmonella/events/25-00063/blast_gene_call/ -g /users/data/Projects/FBI_SOFI/proj/chewBBACA/Resources/dbs_chewBBACA_3/test_enterobase_Salmonella_cgMLSTv2_230207_chewBBACA3.4.0_sizefilter40_st_05p/ -o /dpssi/home/henras/ChewieTest/fbi/ --cpu 6 --cds
```

# chewBBACA original readme

**chewBBACA** is a software suite for the creation and evaluation of core genome and whole genome MultiLocus Sequence 
Typing (cg/wgMLST) schemas and results. The "BBACA" stands for "BSR-Based Allele Calling Algorithm". BSR stands for 
BLAST Score Ratio as proposed by [Rasko DA et al.](http://bmcbioinformatics.biomedcentral.com/articles/10.1186/1471-2105-6-2). The "chew" part adds extra coolness to the name and could be thought of as "Comprehensive and Highly Efficient Workflow". chewBBACA allows to define the target loci in a schema based on multiple genomes (e.g. define target loci based on the distinct loci identified in a dataset of high-quality genomes for a species or lineage of interest) and performs allele calling to determine the allelic profiles of bacterial strains, easily scaling to thousands of genomes with modest computational resources. chewBBACA includes functionalities to annotate the schema loci, compute the set of loci that constitute the core genome for a given dataset, and generate interactive reports for schema and allele calling results evaluation to enable an intuitive analysis of the results in surveillance and outbreak detection settings or population studies. Pre-defined cg/wgMLST schemas can be downloaded from [Chewie-NS ](https://chewbbaca.online/) or adapted from other cg/wgMLST platforms.

### Check the [documentation](https://chewbbaca.readthedocs.io/en/latest/index.html) for implementation details and guidance on using chewBBACA.

## News

## 3.4.1 - 2025-07-30

- Changed the `-max_target_seqs` value used by the [select_representatives](https://github.com/B-UMMI/chewBBACA/blob/69afd188be8637f5f5adfcf03dc5b1129b91d69b/CHEWBBACA/AlleleCall/allele_call.py#L1750) function to the square of the number of potential new representative alleles or to a minimum of 100. This change tries to fix an issue where BLASTp would not report the self-alignment for some alleles because it reached the limit of the number of alignments to report before reporting all self-alignments (e.g. for very large datasets, the number of potential new representatives may lead to a number of alignments that exceeds the value passed to `-max_target_seqs`).

Check our [Changelog](https://github.com/B-UMMI/chewBBACA/blob/master/CHANGELOG.md) to learn about the latest changes.

## Citation

When using chewBBACA, please use the following citation:

> Silva M, Machado MP, Silva DN, Rossi M, Moran-Gilad J, Santos S, Ramirez M, Carriço JA. 2018. chewBBACA: A complete suite for gene-by-gene schema creation and strain identification. Microb Genom 4:000166. [doi:10.1099/mgen.0.000166](doi:10.1099/mgen.0.000166)
