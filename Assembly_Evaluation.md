### Q7-8: The Canu report and log files provide information about read correction, trimming and unitigging. “spades.log” records the input data, parameters, k-mer sizes, completion status and possible warnings. These reports help assess whether enough long-read data was available and whether the assembly process completed normally. Several intermediate steps generate informative output about the assembly. For example, assembler log files provide information about the progress of correction, graph construction and simplification, as well as warnings or errors. 
### Q10: I would not expect identical results from different assemblers, even with the same data. They use different algorithms, read-correction methods and graph simplification strategies.
### Q11: k-mers are how many strings of length k are shared by the two reads. A smaller k-mer can make it easier to connect reads, especially when reads are short or coverage is limited, but it is less specific and can increase graph complexity and computational time. A larger k-mer is more specific and can reduce graph complexity, making repeats easier to resolve. However, larger k-mers are more sensitive to sequencing errors, because an error can prevent matching k-mers from being found and may break the assembly graph.
### Q12: Read correction corrects sequencing errors in the reads before assembly. It uses overlap or k-mer evidence from other reads to fix likely wrong bases and small insertion/deletion errors. This reduces false k-mers that would otherwise create tips and bubbles in the assembly graph, making the assembly process simpler and more accurate.

## Quast Evaluation
<img width="640" height="528" alt="Screenshot 2026-04-28 at 13 49 32" src="https://github.com/user-attachments/assets/1aa5c22e-62b2-4856-9614-a1b146eb6935" />

#### The second column "contig" refers to Hybrid Assembly contigs(combine Illumina short reads and Nanopore long reads). I expect 7 contigs (based on the thesis, E745 probably include 1 chromosome and 6 plasmids). PacBio produces 10 contigs, SPAdes produces 45 contigs(Q9). The largest contig is 2775136 bp in the PacBio assembly and 840748 bp in the hybrid assembly(Grade5-Analysis1-Q2). The published E745 genome size is 3,168,410 bp ≈ 3.17 Mb, PacBio is closer to this length(Grade5-Analysis1-Q4). Since Pacbio assembly includes less number of contigs and has higher N50, lower L50, it is better according to basic statistics.

## BUSCO Evaluation
### Grade5-Analysis2-Q1: BUSCO was run using both the generic bacteria_odb12 dataset and the more specific enterococcaceae_odb12 dataset. Since Enterococcus faecium belongs to the family Enterococcaceae, the enterococcaceae_odb12 dataset is the most appropriate for interpreting assembly completeness. 

### Pacbio
<img width="583" height="394" alt="Screenshot 2026-04-28 at 14 12 06" src="https://github.com/user-attachments/assets/e91d26ac-31bf-4c2a-a05a-3e3a2120ffb0" />

#### Grade5-Analysis2-Q2: One fragmented gene is 1719at81852. This means that BUSCO only found part of the expected conserved single-copy ortholog in the assembly. Maybe because the gene sequence is interrupted by an assembly error, located near a contig break or insufficient read support in that region. 
#### Grade5-Analysis2-Q3:One multi-copy BUSCO gene is 1360at81852, which appeares twice in the BUSCO full table. The two copies are located on tig00000001 and tig00000002. This gene is identified as guaA(GMP synthase gene), which encodes GMP synthase, an enzyme involved in purine nucleotide biosynthesis.

### Hybrid
<img width="576" height="394" alt="Screenshot 2026-04-28 at 14 12 30" src="https://github.com/user-attachments/assets/de1ca6b3-ea0a-48df-b13b-2acfe18da91b" />

#### The PacBio assembly showed better contiguity, with fewer contigs (10 vs 45) and a higher N50 (2 Mb vs 488 kb). However, the Hybrid assembly showed slightly higher BUSCO completeness (99.6% vs 98.5%) and fewer fragmented and missing BUSCOs. This suggests that the PacBio assembly is structurally more continuous, while the Hybrid assembly better recovers conserved gene content.

### Q13-14: A direct comparison with a reference assembly was not possible because no suitable reference assembly was available for this strain. Therefore, I evaluated the assembly using reference-free metrics such as the number of contigs, total assembly size, largest contig, N50. Taken together, both assemblies had very high completeness scores. The difference in BUSCO completeness was relatively small compared with the much larger difference in assembly contiguity. Therefore, the PacBio assembly was considered the better overall assembly.(Grade5-Analysis1-Q1/3)