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
   -git add .
   -git commit -m "Setting up Part A"
   
   ```
     
The output was:
     
   ```
  -trimgalore.sh was created inside the scripts folder.
  -[main (root-commit) 4bc2ae0] Setting up Part A
 49 files changed, 422 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 data/ERR10802863_R1.fastq.gz
 create mode 100644 data/ERR10802863_R2.fastq.gz
 create mode 100644 data/ERR10802863_R2_fastqc.html
 create mode 100644 data/ERR10802863_R2_fastqc.zip
 create mode 100644 data/ERR10802864_R1.fastq.gz
 create mode 100644 data/ERR10802864_R2.fastq.gz
 create mode 100644 data/ERR10802865_R1.fastq.gz
 create mode 100644 data/ERR10802865_R2.fastq.gz
 create mode 100644 data/ERR10802866_R1.fastq.gz
 create mode 100644 data/ERR10802866_R2.fastq.gz
 create mode 100644 data/ERR10802867_R1.fastq.gz
 create mode 100644 data/ERR10802867_R2.fastq.gz
 create mode 100644 data/ERR10802868_R1.fastq.gz
 create mode 100644 data/ERR10802868_R2.fastq.gz
 create mode 100644 data/ERR10802869_R1.fastq.gz
 create mode 100644 data/ERR10802869_R2.fastq.gz
 create mode 100644 data/ERR10802870_R1.fastq.gz
 create mode 100644 data/ERR10802870_R2.fastq.gz
 create mode 100644 data/ERR10802871_R1.fastq.gz
 create mode 100644 data/ERR10802871_R2.fastq.gz
 create mode 100644 data/ERR10802874_R1.fastq.gz
 create mode 100644 data/ERR10802874_R2.fastq.gz
 create mode 100644 data/ERR10802875_R1.fastq.gz
 create mode 100644 data/ERR10802875_R2.fastq.gz
 create mode 100644 data/ERR10802876_R1.fastq.gz
 create mode 100644 data/ERR10802876_R2.fastq.gz
 create mode 100644 data/ERR10802877_R1.fastq.gz
 create mode 100644 data/ERR10802877_R2.fastq.gz
 create mode 100644 data/ERR10802878_R1.fastq.gz
 create mode 100644 data/ERR10802878_R2.fastq.gz
 create mode 100644 data/ERR10802879_R1.fastq.gz
 create mode 100644 data/ERR10802879_R2.fastq.gz
 create mode 100644 data/ERR10802880_R1.fastq.gz
 create mode 100644 data/ERR10802880_R2.fastq.gz
 create mode 100644 data/ERR10802881_R1.fastq.gz
 create mode 100644 data/ERR10802881_R2.fastq.gz
 create mode 100644 data/ERR10802882_R1.fastq.gz
 create mode 100644 data/ERR10802882_R2.fastq.gz
 create mode 100644 data/ERR10802883_R1.fastq.gz
 create mode 100644 data/ERR10802883_R2.fastq.gz
 create mode 100644 data/ERR10802884_R1.fastq.gz
 create mode 100644 data/ERR10802884_R2.fastq.gz
 create mode 100644 data/ERR10802885_R1.fastq.gz
 create mode 100644 data/ERR10802885_R2.fastq.gz
 create mode 100644 data/ERR10802886_R1.fastq.gz
 create mode 100644 data/ERR10802886_R2.fastq.gz
 create mode 100644 scripts/trimgalore.sh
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
   sbatch scripts/trimgalore.sh data/ERR10802863_R1.fastq.gz data/ERR10802863_R2.fastq.gz results/trim_ERR10802863
   ```
The output was:
     
   ```
  Submitted batch job 37875095
   ```
   
9. Monitor the job, and when it’s done, check that everything went well (if it didn’t, redo until you get it right). In your README.md, explain your monitoring and checking process. Then, remove all outputs (Slurm log files and TrimGalore output files) produced by this test-run.

I used the following command:
     
   ```bash
   - squeue -u $USER -l 
   -ls
   - tail trim-galore-*.log
   - ls results/trim_ERR10802863
   
   To remove
   -rm -r results/trim_ERR10802863
   -rm trim-galore-*.log

   ```
     
The output was:
     
   ```
   - Sun Oct 19 19:15:53 2025
             JOBID PARTITION     NAME     USER    STATE       TIME TIME_LIMI  NODES NODELIST(REASON)
          37874621       cpu ondemand mendezur  RUNNING    1:22:28   4:00:00      1 p0224
    - data  README.md  results  scripts  trim-galore-37875095.log
    - ==> trim-galore-37875068.log <==

igzip command line interface 2.31.0
igzip detected. Using igzip for decompressing

No quality encoding type selected. Assuming that the data provided uses Sanger encoded Phred scores (default)

Output will be written into the directory: /fs/ess/PAS2880/users/mendezurbano2/GA4_Final/results/trim_ERR10802863/
igzip: Failed to open data/ERR10802863_1.fastq.gz : No such file or directory
Input file 'data/ERR10802863_1.fastq.gz' seems to be completely empty. Consider respecifying!


==> trim-galore-37875095.log <==
INFO:    gocryptfs not found, will not be able to use gocryptfs

                        Quality-/Adapter-/RRBS-/Speciality-Trimming
                                [powered by Cutadapt]
                                  version 0.6.10

                               Last update: 02 02 2023

# Successfully finished script trimgalore.sh
Sun Oct 19 07:15:15 PM EDT 2025
drwxrwx---+ 2 mendezurbano2 PAS2880 4.0K Oct 17 13:33 trim_ERR10802863
- ERR10802863_R1.fastq.gz_trimming_report.txt  ERR10802863_R1_val_1_fastqc.zip  ERR10802863_R2.fastq.gz_trimming_report.txt  ERR10802863_R2_val_2_fastqc.zip
ERR10802863_R1_val_1_fastqc.html             ERR10802863_R1_val_1.fq.gz       ERR10802863_R2_val_2_fastqc.html             ERR10802863_R2_val_2.fq.gz
    -(My job seems to be and succeeded. First I can see that the job is running, is in my user and it is in the time I specified. Besides that, I checked the output files using the command ls to make sure my log was there. And then I checked the marker line to see if the line that indicate my job was successfully printed.

    -I removed all the outputs.
   ```
10. Illumina sequencing uses colors to distinguish between nucleotides as they are being added during the sequencing-by-synthesis process. However, newer Illumina machines (Nextseq and Novaseq) use a different color chemistry than older ones, and this newer chemistry suffers from an artefact that can erroneously produce strings of Gs (“poly-G”) with high quality scores. Those Gs should really be Ns instead, and occur especially at the end of reverse (R2) reads.
In the FastQC outputs for the R2 file that you just produced with TrimGalore (recall that it runs FastQC after trimmming!), do you see any evidence for this problem? Explain.


   ```bash
Yes, we can see evidence of the poly-G since in our per base sequence quality we saw that the quality drops in the red zone, indicating poor quality. Also, the per base content showed the G lines spikes much more at the end. Finally the GC distribution normal shape.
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

