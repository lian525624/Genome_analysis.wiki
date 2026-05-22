# Illumina 

### Q3-4: The Illumina dataset started with 1,666,667 read pairs. After trimming, 1,665,203 pairs survived as paired reads, and no read pairs were completely dropped. Therefore, no complete read pairs were discarded, but 1,464 individual reads were removed during trimming. It will have minimal impact to future analyses because the number of lost reads is extremely small.

## Before trimming(Q1)
### R1:
<img width="651" height="790" alt="Screenshot 2026-04-16 at 15 23 15" src="https://github.com/user-attachments/assets/1c5e0cd4-3ae8-4f54-a888-31cc91642453" />

### R2:
<img width="611" height="743" alt="Screenshot 2026-04-16 at 15 26 16" src="https://github.com/user-attachments/assets/9e2c81de-5729-435b-a7b1-2a0052a7fdab" />

#### We could observed that R1 has a good quality even without trimming, but there is a clear decline in quality toward the end of the R2 (the last bases show substantial variation and lower-quality scores).

## After trimming(Q5)
### R1:
<img width="881" height="789" alt="Screenshot 2026-04-21 at 09 12 22" src="https://github.com/user-attachments/assets/e206173f-12da-42a6-a201-d5ae79e8ef35" />

### R2:
<img width="839" height="748" alt="Screenshot 2026-04-21 at 09 13 53" src="https://github.com/user-attachments/assets/58daf23a-ac6c-4999-a143-cf1a732744c6" />

#### The improvement was mainly limited to the first few positions and was largely due to the removal of the first 15 bp by HEADCROP, rather than a substantial overall improvement in read quality. So the quality actually didn't get a significant improvement after trimming. 
#### And after discussing FastQC results with TA, it appears that adapter sequences had already been removed from the raw data. So removing the first 15 bp with HEADCROP may have discarded useful sequence information, I'll use the untrimmed reads to do the further analysis.

# RNA reads (take ERR1797970 as example)

### Q3-4: For the RNA-seq data, around 4–6% of read pairs were discarded after trimming. In most samples, this corresponded to approximately 0.9–1.5 million read pairs being removed. Discarding reads after trimming reduces the total number of reads available for analysis, which may slightly reduce sequencing depth and affect lowly expressed genes. However, the discarded reads are likely low-quality or adapter-contaminated, so removing them can improve mapping accuracy and make the downstream results more reliable.

## Before trimming(Q4)
### R1:
<img width="874" height="778" alt="Screenshot 2026-05-18 at 11 02 38" src="https://github.com/user-attachments/assets/755cf91e-ffd2-4dd5-83d1-ae1a40aa3e1a" />


### R2:
<img width="871" height="779" alt="Screenshot 2026-05-18 at 11 04 04" src="https://github.com/user-attachments/assets/56dc2e2b-2e7f-4a45-9859-f55ebcc40a1b" />

### Adapter contamination in all untrimmed RNA data
<img width="641" height="488" alt="Screenshot 2026-05-18 at 11 11 05" src="https://github.com/user-attachments/assets/3ee6f176-f322-4bb9-b130-05360123b7e3" />

#### Most raw RNA-seq samples showed similar FastQC failures, including adapter content, overrepresented sequences, sequence duplication levels, and biased base/GC content. These fails were likely caused by adapter contamination and library preparation biases. Adapter contamination could affect downstream analyses by reducing mapping efficiency or causing incorrect alignments.

## After trimming(Q5)
### R1:
<img width="857" height="774" alt="Screenshot 2026-05-18 at 11 15 06" src="https://github.com/user-attachments/assets/8d27adc8-0fce-4f3f-abea-134da1ca8704" />

### R2:
<img width="857" height="774" alt="Screenshot 2026-05-18 at 11 15 19" src="https://github.com/user-attachments/assets/4f90f1ee-d96c-4288-85cf-a247ee59813e" />

### Adapter content after trimming
<img width="601" height="450" alt="Screenshot 2026-05-18 at 11 22 09" src="https://github.com/user-attachments/assets/22ba6b28-b49c-4dc1-be5d-e14920ce4b43" />

#### After trimming, the overall quality improved: adapter content passed, sequence length distribution became more expected after removing low-quality bases, and the main per-base quality remained good. Some warnings or fails, such as duplication levels and overrepresented sequences, still remained, but these can be common in RNA-seq because highly expressed transcripts may produce many repeated reads. Overall, trimming removed the most problematic adapter contamination and improved the data quality for downstream alignment and differential expression analysis.

### Q2: Fail are typically caused by adapter contamination, poor sequencing chemistry leading to a drop in base quality at the read ends, or PCR over-amplification/sample contamination causing biased GC content and high duplication levels. These issues can significantly lower genome mapping rates and introduce technical noise, which reduces the statistical power of downstream analysis.

### Q6: I used LEADING:15, TRAILING:3, and SLIDINGWINDOW:4:15. This means that bases with quality below 15 were removed from the start of reads, and reads were trimmed when the average quality in a 4-base sliding window dropped below 15. The trailing threshold was set to 3, so only very low-quality bases at the end were removed. These thresholds were chosen to improve read quality while avoiding over-trimming and retaining enough sequence length for reliable downstream alignment.
