## PCA plot
<img width="509" height="177" alt="Screenshot 2026-05-13 at 15 21 58" src="https://github.com/user-attachments/assets/b1f3bbfe-0b43-4c41-9f6e-9699df24cc13" />

#### As we could observed, BH and Serum cluster well within each group and are clearly separated from each other. Especially along PC1, which explains 93% variance. However, one Serum sample is slightly separated along PC2 (3% variance), this likely reflects a small degree of within-group variation, which is much weaker than the difference between the two classes.

## Volcano plot
<img width="688" height="514" alt="Screenshot 2026-05-13 at 15 31 49" src="https://github.com/user-attachments/assets/17267f3d-e345-4536-bb16-51eee93584c3" />

#### The volcano plot indicates widespread differential gene expression in E745 grown in serum compared with rich medium. Both up-regulated and down-regulated genes are detected, although several of the most significant genes are strongly up-regulated. This suggests that serum triggers substantial transcriptional reprogramming, with induced genes showing strong expression changes, while many repressed genes appear to converge on translation- and growth-related functions.

## COG enrichment
<img width="555" height="472" alt="Screenshot 2026-05-13 at 15 58 04" src="https://github.com/user-attachments/assets/0048216e-8bed-4868-9d77-771680027cc8" />

### F: Nucleotide transport and metabolism
### O: Posttranslational modification, protein turnover, chaperones
### I: Lipid transport and metabolism
### H: Coenzyme transport and metabolism
### J: Translation, ribosomal structure and biogenesis
#### E745 displayed broad transcriptional reprogramming when grown in serum compared with rich medium. Functional enrichment analysis showed that genes involved in translation, ribosomal structure and biogenesis were overrepresented among down-regulated genes, suggesting reduced investment in growth-related processes in serum. In contrast, categories such as nucleotide transport and metabolism were enriched among up-regulated genes, indicating metabolic adaptation to the serum environment.

## GO enrichment
<img width="789" height="544" alt="Screenshot 2026-05-13 at 16 37 23" src="https://github.com/user-attachments/assets/2194a219-9da1-44fb-a7a6-37ab8d50971b" />


#### No significant GO enrichment was detected among the up-regulated genes.
#### GO enrichment analysis of down-regulated genes revealed significant enrichment of terms related to ribosome, ribosomal subunit, structural constituent of ribosome, and protein metabolic process. This suggests that E745 reduces translation- and growth-associated functions when grown in serum compared with rich medium.

### Although no significant functional enrichment was detected among the up-regulated genes, the volcano plot indicates that many highly significant differentially expressed genes are in fact up-regulated. This may suggest that the up-regulated genes are functionally more heterogeneous, and therefore do not converge on specific GO categories strongly enough to produce significant enrichment.