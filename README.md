# **Assignment IV: Slurm batch jobs**

## **Part A: Setting up & Git**

4. Inside dir GA4, also create dirs scripts and results. We’ll make your dir self-contained again (like a typical situation for a research project) by copying some data into it:

  I used the following command:
     
   ```bash
   1. mkdir data scripts results  'then'
   2. cp -rv ../garrigos-data/fastq data
   ```
     
   The output was:
     
   ```
'../garrigos-data/fastq' -> 'data'
'../garrigos-data/fastq/ERR10802863_R1.fastq.gz' -> 'data/ERR10802863_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802863_R2.fastq.gz' -> 'data/ERR10802863_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802864_R1.fastq.gz' -> 'data/ERR10802864_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802864_R2.fastq.gz' -> 'data/ERR10802864_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802865_R1.fastq.gz' -> 'data/ERR10802865_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802865_R2.fastq.gz' -> 'data/ERR10802865_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802866_R1.fastq.gz' -> 'data/ERR10802866_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802866_R2.fastq.gz' -> 'data/ERR10802866_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802867_R1.fastq.gz' -> 'data/ERR10802867_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802867_R2.fastq.gz' -> 'data/ERR10802867_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802868_R1.fastq.gz' -> 'data/ERR10802868_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802868_R2.fastq.gz' -> 'data/ERR10802868_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802869_R1.fastq.gz' -> 'data/ERR10802869_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802869_R2.fastq.gz' -> 'data/ERR10802869_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802870_R1.fastq.gz' -> 'data/ERR10802870_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802870_R2.fastq.gz' -> 'data/ERR10802870_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802871_R1.fastq.gz' -> 'data/ERR10802871_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802871_R2.fastq.gz' -> 'data/ERR10802871_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802874_R1.fastq.gz' -> 'data/ERR10802874_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802874_R2.fastq.gz' -> 'data/ERR10802874_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802875_R1.fastq.gz' -> 'data/ERR10802875_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802875_R2.fastq.gz' -> 'data/ERR10802875_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802876_R1.fastq.gz' -> 'data/ERR10802876_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802876_R2.fastq.gz' -> 'data/ERR10802876_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802877_R1.fastq.gz' -> 'data/ERR10802877_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802877_R2.fastq.gz' -> 'data/ERR10802877_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802878_R1.fastq.gz' -> 'data/ERR10802878_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802878_R2.fastq.gz' -> 'data/ERR10802878_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802879_R1.fastq.gz' -> 'data/ERR10802879_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802879_R2.fastq.gz' -> 'data/ERR10802879_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802880_R1.fastq.gz' -> 'data/ERR10802880_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802880_R2.fastq.gz' -> 'data/ERR10802880_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802881_R1.fastq.gz' -> 'data/ERR10802881_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802881_R2.fastq.gz' -> 'data/ERR10802881_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802882_R1.fastq.gz' -> 'data/ERR10802882_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802882_R2.fastq.gz' -> 'data/ERR10802882_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802883_R1.fastq.gz' -> 'data/ERR10802883_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802883_R2.fastq.gz' -> 'data/ERR10802883_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802884_R1.fastq.gz' -> 'data/ERR10802884_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802884_R2.fastq.gz' -> 'data/ERR10802884_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802885_R1.fastq.gz' -> 'data/ERR10802885_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802885_R2.fastq.gz' -> 'data/ERR10802885_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802886_R1.fastq.gz' -> 'data/ERR10802886_R1.fastq.gz'
'../garrigos-data/fastq/ERR10802886_R2.fastq.gz' -> 'data/ERR10802886_R2.fastq.gz'
'../garrigos-data/fastq/ERR10802863_R2_fastqc.zip' -> 'data/ERR10802863_R2_fastqc.zip'
'../garrigos-data/fastq/ERR10802863_R2_fastqc.html' -> 'data/ERR10802863_R2_fastqc.html'
   ```

5. As a starting script, store the code below in a shell script scripts/trimgalore.sh. This is a script to run TrimGalore, which should be very similar to your final script from last week’s exercises.

I used the following command:
     
   ```bash
   -touch scripts/trimgalore.sh
   
   ```
     
The output was:
     
   ```
  trimgalore.sh was created inside the scripts folder.
```



## **Part B: A TrimGalore batch job**

You’ll start with the TrimGalore script you just created, which should be much like that from last week’s exercises. But this time, instead of running the TrimGalore script “directly” with bash, you will submit it as a batch job. Then, in the next section, you will submit many batch jobs at the same time: one for each sample.

6. Add Sbatch options to the top of the TrimGalore shell script to specify:

- The account/project you want to use
- The number of cores you want to reserve: use 8
- The amount of time you want to reserve: use 30 minutes
- The desired file name of Slurm log file
- That Slurm should email you upon job failure
- Optional: you can try other Sbatch options you’d like to test

I added these options:
     
   ```bash
   -#!/bin/bash
#!/bin/bash
#SBATCH --account=PAS2880
#SBATCH --cpus-per-task=8
#SBATCH --time=00:30:00
#SBATCH --job-name=trim-galore
#SBATCH --output=trim-galore-%j.log
#SBATCH --mail-type=FAIL
#SBATCH --mail-user=mendezurbano.2@osu.edu
   ```
  
     


6. Save the script below as scripts/concat.sh. Run it to concatenate the two FASTQ files you copied to data/ earlier. (Input files can remain compressed and therefore, so will the output file be.)

I used the following command:
     
   ```bash
   apptainer exec oras://community.wave.seqera.io/library/trim-galore:0.6.10--bc38c9238980c80e \
  trim_galore --help
   ```
     
The output was:
     
   ```
  -j/--cores INT -> --cores 2 would use 2 cores to read the input
                        (probably not at a high usage though), 2 cores to write to the output (at moderately high usage), and 
                        2 cores for Cutadapt itself + 2 additional cores for Cutadapt (not sure what they are used for) + 1 core
                        for Trim Galore itself.

  Added to the trim_galore command: --cores 8 \
   ```


7. To test the script and batch job submission, submit the script as a batch job only for sample ERR10802863.

I used the following command:
     
   ```bash
   sbatch scripts/trimgalore.sh data/ERR10802863_1.fastq.gz data/ERR10802863_2.fastq.gz results/trim_ERR10802863
   ```
The output was:
     
   ```
  Submitted batch job 37842738
   ```
   
9. Monitor the job, and when it’s done, check that everything went well (if it didn’t, redo until you get it right). In your README.md, explain your monitoring and checking process. Then, remove all outputs (Slurm log files and TrimGalore output files) produced by this test-run.

I used the following command:
     
   ```bash
   - squeue -u $USER -l 
   - ls -lh results/
   - tail 
   ```
     
The output was:
     
   ```
   - Fri Oct 17 13:50:49 2025
             JOBID PARTITION     NAME     USER    STATE       TIME TIME_LIMI  NODES NODELIST(REASON)
          37842459       cpu ondemand mendezur  RUNNING    2:26:47   4:00:00      1 p0223
    - total 512
drwxrwx---+ 2 mendezurbano2 PAS2880 4.0K Oct 17 13:33 trim_ERR10802863
    -(My job seems to be and succeeded. First I can see that the job is running, is in my user and it is in the time I specified. Besides that, I checked using the command ls to make sure my log was there. And then I checked the marker line to see if the line that indicate my job was successfully printed.
   ```
10. Illumina sequencing uses colors to distinguish between nucleotides as they are being added during the sequencing-by-synthesis process. However, newer Illumina machines (Nextseq and Novaseq) use a different color chemistry than older ones, and this newer chemistry suffers from an artefact that can erroneously produce strings of Gs (“poly-G”) with high quality scores. Those Gs should really be Ns instead, and occur especially at the end of reverse (R2) reads.
In the FastQC outputs for the R2 file that you just produced with TrimGalore (recall that it runs FastQC after trimmming!), do you see any evidence for this problem? Explain.



     
   ```bash
The FastQC report for R2 shows a strong G bias at read ends, indicating a poly-G artifact typical of newer Illumina platforms.
   ```
     


11. We’ll assume that the data was indeed produced with the newer Illumina color chemistry. In the TrimGalore help info, find the relevant TrimGalore option to deal with the poly-G probelm, and again add the relevant line(s) from the help info to your README.md. Then, use the TrimGalore option you found, but don’t change the quality score threshold from the default.

```
--illumina              Adapter sequence to be trimmed is the first 13bp of the Illumina universal adapter
                        'AGATCGGAAGAGC' instead of the default auto-detection of adapter sequence
 ```

11. It turns out that your collaborator has been using an older version of Trim-Galore to trim other FASTQ files in the same project, so you decide that it will be best if you use that same version as well. Find a container for Trim-Galore version 0.5.0 and test-run it with the same command as above. Are the versions printed in both cases as expected?

```bash
  sbatch scripts/trimgalore.sh data/ERR10802863_1.fastq.gz data/ERR10802863_2.fastq.gz results/trim_ERR10802863
   ```
```
Submitted batch job 37843047
 ```


12. Rerun TrimGalore with the added color-chemistry option. Check all outputs and confirm that usage of this option made a difference. Then, remove all outputs produced by this test-run again..

I used the following command:
     
   ```bash
   pandoc -v
   ```
     
The output was:
     
   ```
  OSC version:'pandoc 2.14.0.3'
  Output: Compiled with pandoc-types 1.22.1, texmath 0.12.3.3, skylighting 0.10.5.2,
citeproc 0.4.0.1, ipynb 0.1.0.1
User data directory: /users/PAS2880/mendezurbano2/.local/share/pandoc
Copyright (C) 2006-2021 John MacFarlane. Web:  https://pandoc.org
This is free software; see the source for copying conditions. There is no
warranty, not even for merchantability or fitness for a particular purpose.

Most recent version on internet: 'Pandoc 3.8.2' (https://pandoc.updatestar.com/en) for more info.
   ```

## **Bonus: Modify the script to rename the output FASTQ files**

- The TrimGalore output FASTQ files are oddly named, ending in _R1_val_1.fq.gz and _R2_val_2.fq.gz – check the output files from your initial run to see this. This is not necessarily a problem, but could trip you up in a next step with these files.

- Therefore, modify your TrimGalore script to rename the output files after running TrimGalore, giving them the same names as the input files. Then, rerun the script to check that your changes were successful.

##**Part C: TrimGalore batch jobs in a loop**

After your test-run, it is time to run TrimGalore on all samples by submitting batch jobs using a loop.

13.  Write a for loop in your README.md to submit a TrimGalore batch job for each pair of FASTQ files that you have in your data dir.

14. Monitor the batch jobs and when they are done, check that everything went well (if it didn’t, redo until you get it right). In your README.md, explain your monitoring and checking process. In this case, it is appropriate to keep the Slurm log files: move them into a dir logs within the TrimGalore output dir.


##**Part D: Publish your repo on Github**

