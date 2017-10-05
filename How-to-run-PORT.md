----

1. [**Running PORT**](https://github.com/itmat/Normalization/wiki/How-to-run-PORT#1-running-port)    
    a. [Recommended workflow](https://github.com/itmat/Normalization/wiki/How-to-run-PORT#a-recommended-workflow)    
    b. [Usage](https://github.com/itmat/Normalization/wiki/How-to-run-PORT#b-usage)    
    c. [Monitoring a PORT run](https://github.com/itmat/Normalization/wiki/How-to-run-PORT#c-monitoring-a-port-run)
2. [**PORT Output Files**](https://github.com/itmat/Normalization/wiki/How-to-run-PORT#2-port-output-files) 

----

### _1. Running PORT_
PORT has two parts: PART1 and PART2.
- In PART1, PORT preprocesses the data using the [normalization factors](https://github.com/itmat/Normalization/wiki#about-port).
- In PART2, PORT performs normalization and quantification.

#### a. Recommended workflow

**First, run `run_normalization` with no pipeline option.**    
If you do not provide any pipeline options, PORT will pause when all steps in PART1 completes.

**Next, check expected number of reads and highly expressed features (exons, introns, and genes).**    
You will have a chance to check the expected number of reads after normalization and the list of highly expressed exons and introns for Exon-Intron-Junction Normalization and the list of highly expressed genes for Gene Normalization. Samples that lower the normalized read depth can be removed from <file of sample dirs> at this point.

**Finally, `run_normalization` with -part2 option.**    
Use -cutoff_highexp <n> option if you choose to filter the high expressers.

#### b. Usage 
Run PORT from the command line as follows:    
 
    run_normalization --sample_dirs <file of sample_dirs> --loc <s> \
    --unaligned <file of fa/fqfiles> --alignedfilename <s> --cfg <cfg file> [options]

_**Arguments and Options:**_    
    
[Required Arguments]        
    
**--sample_dirs &lt;file of sample dirs>**    
Create a text file listing the names of the sample directories (without path).   
example:    

    sample1
    sample2
    sample3
    sample4

**--loc &lt;s>**    
Provide a full path of the directory with the sample directories. See [Input directory structure](https://github.com/itmat/Normalization/wiki/Getting-started#b-input-directory-structure) for detail.   

**--unaligned &lt;file of fa/fqfiles>**    
Create a text file listing the full paths of the input fasta/fastq files.    
example:    

    /path/to/Sample_1.fwd.fq/fa
    /path/to/Sample_1.rev.fq/fa
    /path/to/Sample_2.fwd.fq/fa
    /path/to/Sample_2.rev.fq/fa
    /path/to/Sample_3.fwd.fq/fa
    /path/to/Sample_3.rev.fq/fa
    /path/to/Sample_4.fwd.fq/fa
    /path/to/Sample_4.rev.fq/fa

**--alignedfilename &lt;s>**    
Name of aligned file. Remember, PORT expects all alignment files to have the **_same name_** across samples. See [Alignment files](https://github.com/itmat/Normalization/wiki/Getting-started#ii-alignment-files) for detail.   
    
**--cfg &lt;cfg file>**    
A configuration file for PORT. See [Configuration file](https://github.com/itmat/Normalization/wiki/Getting-started#c-configuration-file) for detail.

[Pipeline Options]   
    
**-part1_part2**    
Use this option if you want to run steps in PART1 and PART2 without pausing.  
          
**-part2**    
Use this option to resume the pipeline at PART2 after running PORT without any pipeline options.    
    
**-alt_out &lt;s>**   
Use this option to redirect the normalized data to an alternate output directory (full path)    
(Default: /path/to/studydir/NORMALIZED_DATA/)    
    
**-h**    
Get a summary of the arguments and options    
    
**-v**    
print version of PORT
    
[Resume Options]    
>You may not change the [Normalization Parameters] with resume option.    
        
**-resume**    
Use this if you have a job that crashed or stopped. This runs a job that has already been initialized or partially run after the last completed step. It may repeat the last completed step if necessary.    
    
**-resume_at "&lt;step>"**    
Use this if you have a job that crashed or stopped. This resumes a job at "&lt;step>". **make sure full step name (found in log file) is given in quotes.** (e.g. -resume_at "1   "STUDY.get_total_num_reads"")    
    

[Normalization Parameters]    
    
**-cutoff_highexp &lt;n>** 
This option sets the cutoff % value to identify highly expressed genes/exons/introns.    
The script will consider individual features (genes/exons/introns) accounting for greater than n(%) of the total reads as high expressers. The pipeline will remove the reads mapping to those features.    
(Default = 100; with the default cutoff, features (genes/exons/introns) expressed >3% will be reported, but will not remove any reads)    
    
**-cutoff_lowexp &lt;n>** 
This option set the cutoff counts to identify low expressers in the final spreadsheets (exon, intron, junction and gene).    The script will remove features with sum of counts less than the set value from all samples.    
(Default = 0; with the default cutoff, features with sum of counts = 0 will be removed from all samples)    
    
[Exon-Intron-Junction normalization only]  
      
**-novel_off**    
set this if you DO NOT want to use the inferred exons/introns for quantification<br> (By default, the pipeline will use inferred exons/introns)    
    
**-min &lt;n>**          
is minimum size of inferred exon for get_novel_exons.pl script (Default = 10)    
    
**-max &lt;n>**        
is maximum size of inferred exon for get_novel_exons.pl script (Default = 1200)    
     
**-depthExon &lt;n>**         
The pipeline splits filtered sam files into reads mapping to 1,2,3,...,n exons and downsamples each separately (Default = 20)    
    
**-depthIntron &lt;n>**       
The pipeline splits filtered sam files into reads mapping to 1,2,3,...,n introns and downsamples each separately (Default = 10)    
     
**-flanking_region &lt;n>**       
This is used for generating list of flanking regions.By default, 5000 bp up/downstream of each gene will be considered a flanking region.    
    
#### c. Monitoring a PORT run

In addition to the STDOUT and STDERR files in `STUDY/logs`, PORT will create a log file called **`STUDY/logs/STUDY.run_normalization.log`**, which you can use to check the status.

All PORT job names begin with the unique `STUDY` name (e.g. "STUDY.get_total_num_reads"). You can stop/kill a PORT run by killing jobs with the names that begin with `STUDY` (e.g. `bkill -J "STUDY*"`).


### _2. PORT Output Files_

