## Strand-specific read counting

#### For read counting, I used the reverse-stranded setting (`-s reverse`) because the RNA-seq library is expected to be reverse-stranded. To confirm this choice, I compared the HTSeq-count summary output under different strand settings and checked categories such as `__no_feature` and `__ambiguous`. The reverse-stranded setting produced the most appropriate counting result, so it was used for the downstream differential expression analysis.

## Percentage of mapped reads
<img width="243" height="172" alt="Screenshot 2026-05-21 at 15 32 14" src="https://github.com/user-attachments/assets/7ed7cea5-a1eb-41b3-b880-02e7fc4d85cc" />

#### Q19: The percentage of reads mapping back to the assembled contigs was high, ranging from 92% to 95% across the samples. This suggests that the assembly captured most of the genomic regions represented in the RNA-seq data. The unmapped reads could be explained by remaining low-quality reads, adapter contamination, contaminant sequences, sequencing errors, or regions that are absent or misassembled in the assembly.

### Q20: If coverage differs between conditions, this may reflect condition-specific gene expression rather than assembly quality alone. Because RNA-seq reads mainly come from expressed genes, and different transcripts are expressed at different levels. Therefore, high-coverage regions probably correspond to highly expressed genes, while low-coverage or zero-coverage regions may represent genes that are weakly expressed, not expressed under the tested condition, or intergenic regions. 

## Difference between replicates(Q21)
<img width="673" height="203" alt="Screenshot 2026-05-21 at 15 51 30" src="https://github.com/user-attachments/assets/d10c3fb0-ce95-4c82-b5df-d6a396cbf223" />

#### According to the percentage of mapped reads across replicates, there's no significant difference in mapping performance. But the PCA plot shows one Serum replicate is separated from the other two along PC2 (explains only 3% of the variance). In contrast, BH and Serum samples are clearly separated along PC1, which explains 93% of the variance. This indicates that the experimental condition is the main source of variation in the dataset. The three BH replicates clustered closely together, while the Serum group showed some within-group variation. But the overall difference between conditions is much stronger than the replicate-level variation.

## Count distribution(Q22)
<img width="576" height="328" alt="Screenshot 2026-05-21 at 15 39 38" src="https://github.com/user-attachments/assets/e3eccfd4-02a3-4278-8b99-01700a805c87" />

#### The distribution of read counts per gene is skewed. A subset of genes have zero or very low counts, while many genes show moderate expression levels, and a smaller number of genes are highly expressed. Because the data were plotted on a log10 scale, the large peak around log10 values of 1.5–2.5 corresponds approximately to genes with 30–300 total counts, indicating that many genes are moderately expressed in this dataset. So most genes appear to be expressed. In this analysis, genes with a total count below 10 across all samples were filtered out before differential expression analysis: `rowSums(counts(dds)) >= 10`. Low-count genes were removed because they contribute little statistical power and may introduce noise into downstream differential expression analysis.