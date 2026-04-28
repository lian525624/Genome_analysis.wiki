# Illumina
## Before trimming
### R1:
<img width="651" height="790" alt="Screenshot 2026-04-16 at 15 23 15" src="https://github.com/user-attachments/assets/1c5e0cd4-3ae8-4f54-a888-31cc91642453" />

### R2:
<img width="611" height="743" alt="Screenshot 2026-04-16 at 15 26 16" src="https://github.com/user-attachments/assets/9e2c81de-5729-435b-a7b1-2a0052a7fdab" />

#### We could observed that R1 has a good quality even without trimming, but there is a clear decline in quality toward the end of the R2 (the last bases show substantial variation and lower-quality scores).

## After trimming
### R1:
<img width="881" height="789" alt="Screenshot 2026-04-21 at 09 12 22" src="https://github.com/user-attachments/assets/e206173f-12da-42a6-a201-d5ae79e8ef35" />

### R2:
<img width="839" height="748" alt="Screenshot 2026-04-21 at 09 13 53" src="https://github.com/user-attachments/assets/58daf23a-ac6c-4999-a143-cf1a732744c6" />

#### The improvement was mainly limited to the first few positions and was largely due to the removal of the first 15 bp by HEADCROP, rather than a substantial overall improvement in read quality. So the quality actually didn't get a significant improvement after trimming. 
#### And after discussing FastQC results with TA, it appears that adapter sequences had already been removed from the raw data. So removing the first 15 bp with HEADCROP may have discarded useful sequence information, I'll use the untrimmed reads to do the further analysis.

# RNA reads
## Before trimming
### R1:


### R2:


#### 

## After trimming
### R1:


### R2:


#### 
