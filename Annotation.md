## Feature types
<img width="142" height="77" alt="Screenshot 2026-05-20 at 18 01 43" src="https://github.com/user-attachments/assets/703f67a3-3493-4f09-9834-6bdd6566ec62" />

#### Q15: Prokka detected protein-coding sequences (CDS), tRNA and tmRNA features. Functional annotations were also assigned to some CDSs, including predicted gene names, product descriptions, GO terms, KEGG pathway and COG categories. I would trust tRNA predictions more because  structural RNAs are highly conserved. CDS predictions are also useful in bacteria because bacterial gene structures are relatively simple. However, the predicted functions of these CDS should be interpreted carefully, because many annotations are based on sequence similarity rather than experimental evidence.

#### Q17: The authors did not provide exact feature counts in the paper, so I could not compare my feature numbers with theirs. Any differences between my annotation and the authors’ annotation could be due to differences in assembly quality, annotation software(mine is canu, only pacbio read is used, didn't polished by illumina reads) and filtering criteria.

## Quality of annotation(Q16)
<img width="418" height="197" alt="Screenshot 2026-05-20 at 22 47 28" src="https://github.com/user-attachments/assets/a27c8eb6-bac2-4201-9f0b-92ff1307b096" />

#### Among 3122 CDSs, 1476 are assigned gene names and 1371 are annotated as hypothetical proteins, indicating that a large proportion CDSs still have uncertain functions. For database annotation coverage, 489 CDSs have GO terms, 1667 have KEGG pathways, and 3000 have COG categories. This suggests that broad functional classification was available for most genes, while more detailed GO-based annotation was available for a smaller subset.
#### Most annotations are supported by significant sequence similarity, with 2992 hits having e-values below 1e-5 and an average alignment score of 547.6. This suggests that the overall annotation confidence is reasonably good. However, some hits had low scores, so not all functional assignments are equally reliable. 

## Hypothetical proteins(Q18)
<img width="1045" height="81" alt="Screenshot 2026-05-20 at 22 34 29" src="https://github.com/user-attachments/assets/3ea64ae0-473a-4a3b-81cb-dc6ce2c8cdcb" />

#### 1371 CDSs are annotated as hypothetical proteins,  about 43.9% of all predicted CDSs. This means that these regions are predicted to encode proteins, but no confident function could be assigned. This is likely because many predicted proteins lack strong similarity to experimentally characterised proteins, or only match conserved proteins with unknown function. It may also reflect limitations of current databases, incomplete sequences, or assembly/annotation uncertainty.
#### To tackle this, I would perform additional functional annotation using databases such as UniProt, Swiss-Prot, InterPro, and eggNOG. Different databases contain different types of evidence, so using multiple databases may help assign putative functions to genes that were initially annotated only as hypothetical proteins.

## purH EggNOG annotation(Grade5-Analysis3-Q1)
<img width="475" height="203" alt="Screenshot 2026-05-21 at 11 40 05" src="https://github.com/user-attachments/assets/0a06ccaf-39b7-456d-ace4-9751cb46c72d" />

#### I selected PHJJKLOP_02556, which is annotated as purH by eggNOG. It is described as “Bifunctional purine biosynthesis protein PurH”. The COG category F indicates that this protein involved in nucleotide transport and metabolism, KEGG orthology further supports its annotation. The KEGG pathway ko00230 represents Purine Metabolism Pathway, and the module M00048 places it in the de novo purine biosynthesis pathway. The KEGG reactions R04560 and R01127 together lead to the production of IMP, an important precursor for AMP and GMP biosynthesis. Overall, these annotations suggest that purH contributes to purine nucleotide biosynthesis, which is required for DNA and RNA synthesis.

## Partially incomplete pathway(Grade5-Analysis3-Q2)
<img width="1205" height="268" alt="Screenshot 2026-05-21 at 12 59 08" src="https://github.com/user-attachments/assets/4a48faf1-dc58-4322-8b7e-3e4d7a488a23" />

#### In KEGG Mapper, the purine metabolism pathway appeared partially incomplete because EC 4.1.1.21 was not detected. This enzyme corresponds to the direct conversion of AIR to CAIR in de novo purine biosynthesis. I searched the eggNOG annotation for EC 4.1.1.21 and found no match. But EC 6.3.4.18 and EC 5.4.99.18 form an alternative bacterial two-step route, converting AIR to N5-CAIR and then N5-CAIR to CAIR. Previous InterPro abstract of AIRC show that AIR-to-CAIR conversion follows different routes in different organisms: bacteria, yeasts and plants commonly use a two-step route, whereas animals use a single AIR carboxylase enzyme. So the pathway could still be functional. In this case, blast or other methods may can't find EC 4.1.1.21 if this enzyme is not expected in bacterial route.

### Grade5-Analysis3-Q3: I find several vancomycin-resistance-associated genes from eggNOG annotation, including vanR, vanZ-like genes, a VanY-like carboxypeptidase, and two vanB-like ligase genes. However, eggNOG alone could not confidently identify all expected genes belong to vancomycin resistance operon. Since it is not an antimicrobial-resistance-specific database, I would use ResFinder to search for the missing genes more specifically.

