### The Canu report and log files provide information about read correction, trimming and unitigging. These reports help assess whether enough long-read data was available and whether the assembly process completed normally. Several intermediate steps generate informative output about the assembly. For example, assembler log files provide information about the progress of correction, graph construction and simplification, as well as warnings or errors.

### I expect 

## Quast Evaluation
<img width="640" height="528" alt="Screenshot 2026-04-28 at 13 49 32" src="https://github.com/user-attachments/assets/1aa5c22e-62b2-4856-9614-a1b146eb6935" />

#### The second column "contig" refers to Hybrid Assembly contigs(combine Illumina short reads and Nanopore long reads). Pacbio assembly includes less number of contigs and has higher N50, lower L50. So Pacbio assembly is better according to basic statistics.

## BUSCO Evaluation
### Pacbio
<img width="583" height="394" alt="Screenshot 2026-04-28 at 14 12 06" src="https://github.com/user-attachments/assets/e91d26ac-31bf-4c2a-a05a-3e3a2120ffb0" />

### Hybrid
<img width="576" height="394" alt="Screenshot 2026-04-28 at 14 12 30" src="https://github.com/user-attachments/assets/de1ca6b3-ea0a-48df-b13b-2acfe18da91b" />

#### The PacBio assembly showed better contiguity, with fewer contigs (10 vs 45) and a higher N50 (2 Mb vs 488 kb). However, the Hybrid assembly showed slightly higher BUSCO completeness (99.6% vs 98.5%) and fewer fragmented and missing BUSCOs. This suggests that the PacBio assembly is structurally more continuous, while the Hybrid assembly better recovers conserved gene content.
### Taken together, both assemblies had very high completeness scores. The difference in BUSCO completeness was relatively small compared with the much larger difference in assembly contiguity. Therefore, the PacBio assembly was considered the better overall assembly.