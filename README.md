# insulin-phylogeny
# Insulin Gene Phylogeny: DNA vs Protein Trees

Comparison of the insulin (INS) gene across 8 vertebrates, using sequence
alignment and Neighbor-Joining trees with bootstrap support.

## Aim
Reconstruct evolutionary relationships from insulin CDS and protein
sequences, and compare the resulting trees with the NCBI Taxonomy tree.

## Species and sequences
| Species | Accession | CDS length (bp) | Protein length (aa) |
|---|---|---|---|
| Homo sapiens | NM_000207.3 | 333 | 110 |
| Pan troglodytes | NM_001008996.2 | 333 | 110 |
| Mus musculus (Ins2) | NM_001185083.2 | 333 | 110 |
| Bos taurus | NM_001185126.1 | 318 | 105 |
| Gallus gallus | NM_205222.3 | 324 | 107 |
| Danio rerio (outgroup) | NM_131056.1 | 327 | 108 |
| Sus scrofa | NM_001109772.2 | 327 | 108 |
| Xenopus tropicalis | NM_001100236.1 | 321 | 106 |

## Methods
1. CDS retrieved from NCBI RefSeq with Biopython (Entrez)
2. Validation with BLAST (all top hits 100% identity to own record)
3. DNA and protein multiple sequence alignment (Clustal Omega)
4. Distance matrices (identity for DNA, BLOSUM62 for protein)
5. Neighbor-Joining trees, 100 bootstrap replicates, rooted on zebrafish
6. Comparison with the NCBI Taxonomy tree
7. Conservation plot by insulin domain

## Results
![DNA tree](results/dna_tree.png)
![Protein tree](results/protein_tree.png)
![Conservation](results/conservation_plot.png)

- Human + chimp, mammals together, and pig + cow: strongly supported in both trees.
- Mouse placement (DNA tree) and frog placement (protein tree) differ from
  NCBI Taxonomy, both with weak bootstrap support (39 and 58).
- Six cysteines (B7, B19, A6, A7, A11, A20) are conserved in all species.
- Mean conservation: B chain 0.91, A chain 0.90, signal peptide 0.71, C-peptide 0.58.

## Limitations
Single short gene, 8 species, distance-based method only.

## How to run
Open `insulin_phylogeny.ipynb` in Google Colab and run all cells.
Clustal Omega is installed in the notebook with `apt-get install clustalo`.

## Tools
Biopython, Clustal Omega, NCBI BLAST, pandas, matplotlib, seaborn

## Author
Vennila N
