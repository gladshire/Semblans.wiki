Paando can be executed by running the 'paando' binary located in **bin** following installation. A typical Paando execution might look like:
```
paando --config path/to/config.ini --threads 8 --ram 8 --multi
```
If executed without any arguments, or with the '--help' argument, the user will be greeted with the following explanation of basic usage:
```
  ┌──────────────────────────────────────┐
  │  _____                      _        │                                                       
  │ |  __ \                    | |       │                                                       
  │ | |__) |_ _  __ _ _ __   __| | ___   │                                                       
  │ |  ___/ _` |/ _` | '_ \ / _` |/ _ \  │                                                       
  │ | |  | (_| | (_| | | | | (_| | (_) | │                                                       
  │ |_|   \__,_|\__,_|_| |_|\__,_|\___/  │                                                       
  └──────────────────────────────────────┘

                    P  -ipeline for the                                                              
                    A  -ssembly and                                                                  
                    An -alysis of                                                                    
                    D  -e novo                                                                       
       transcript-  O  -mics datasets                                                                
  ────────────────────────────────────────

A C++ package enabling the bulk retrieval,                                                           
assembly, and analysis of de novo transcriptomes                                                     
from multiple individuals
                                                                           
  ────────────────────────────────────────

USAGE:

  paando [--help/-h] [COMMAND] [--config/-cfg]
         [--threads/-t] [--ram/-r] [--multi/-m]
         [--retain/-f] [--verbose/-v]

ARGUMENTS:

  [COMMAND]
    preprocess       Performs pre-assembly steps only
    assemble         Performs de novo assembly step only
    postprocess      Performs post-assembly steps only
    all (default)    Performs all steps in pipeline

  -cfg, --config               Specifies path to configuration file (REQUIRED)
  -t,   --threads              Specifies number of threads/CPU cores to employ
  -r,   --ram                  Specifies ammount of memory/RAM (GB) to dedicate
  -m,   --multi                Perform assembly from multiple SRA runs
  -f,   --retain               Prevents deletion of intermediate files in pipeline
  -v,   --verbose              Prints all output from Paando and sub-programs
  -h,   --help                 Displays this help screen
```
# Explanation of arguments and flags
* ```[COMMAND]```: Specifies which steps in the pipeline will be performed. This argument can be one of four options
  * ```preprocess``` tells Paando to perform all steps up to, but not including, assembly. These are, in order: quality analysis, error correction, trimming of adapter sequences, filtration of foreign reads, and removal of over-represented reads.
  * ```assemble``` tells Paando to perform only the *de novo* assembly step. Optionally, the user can include the '--multi' flag, which instructs Paando to perform a combined assembly from all read runs sharing the same organism name.
  * ```postprocess``` tells Paando to perform all steps following *de novo* assembly. These are, in order: removal of chimeric transcripts, clustering and removal of redundant transcripts, and finally the output of coding sequences and their translated products.
  * ```all``` **(default)** tells Paando to perform all of the above commands in sequence, beginning with data retrieval from NCBI and ending with generation of coding sequences and their protein products. If the **[COMMAND]** argument is left blank, this is the command Paando will perform.

* ```-cfg / --config``` **(REQUIRED)**: This argument should be followed by the path to a config file that specifies options for Paando. A template config file is included with the current build. The config file is explained in detail farther down this page.

* ```-t / --threads```: This argument should be followed by the number of threads the user would like to dedicate towards the Paando run. If not invoked, only one thread will be used. However, as many of the contained programs can be CPU-heavy, a one-thread Paando run could take a very long time. For more complex data, users might want to dedicate **at least 8 threads** to get reasonable runtimes.

* ```-r / --ram```: This argument should be followed by the amount of RAM (in gigabytes) the user would like to dedicate towards the Paando run. If not invoked, only one gigabyte will be used. Again, many of the contained programs run far faster when given more RAM to work with. Especially for more complex data, users might want to dedicate **at least 8 GB of RAM** to get reasonable runtimes.

* ```-m / --multi```: This flag should only be used if the user is running the **assemble** or **all (or leaving blank)** command. It will inform Paando that only one assembly should be performed for all short read runs sharing an organism name. For example, if five separate read files exist for *Drosophila melanogaster* and '--multi' is invoked, Paando will use all five read files to generate a single, representative *de novo* assembly for that organism. If not invoked, Paando will treat them separately, and perform five independent assemblies.

* ```-i / --retain-intermediates```: This flag tells Paando whether to keep or discard intermediate files in the assembly pipeline. If included, Paando will not delete any intermediates. By default, all intermediate files are deleted for space-saving purposes.

* ```-h / --help```: This flag will simply display the above-shown help screen.

# The config file

To enable easy terminal-based execution, Paando utilizes an INI config file for many of its more granular options. A template config file, **config.ini**, is included with Paando. The options contained within the config file are discussed here. In future builds, Paando will abstract interaction with the config file from the user, but for now, it is required.

The template config file looks like this:
```
[General]
project_name = project
output_directory = ./
ncbi_api_key = 
local_data_directory = 
reference_proteome_path = 
log_file = 

[Pipeline]
pre_quality_check = true
error_correction = true
trim_adapter_seqs = true
filter_foreign_reads = true
remove_overrepresented = true
remove_chimera_reads = true
cluster_filtering = true

[Local files]
# Local_single_end.fq
# Local_paired_end_1.fq Local_paired_end_2.fq

[SRA accessions]
# SRR21719547
# SRR21719548
# SRR21719549
# SRR21719550
# SRR21719551

[Assembly groups]
# AssemblyFilePrefix = SRR21719547, SRR21719548, SRR21719549

[Kraken2 settings]
confidence_threshold = 0.2
min_hit_groups = 2
db_directory = 

[Kraken2 filter order]
archaea
bacteria
viral
fungi
human
plant
```
The file is subdivided into four separate sections, the options within which are described below in detail:
## [General]
This section in the config file contains mostly high-level options for running Paando. In order, these are explained here:
* ```project_name```: This will specify the name of the directory in which the Paando execution will store all input and output files produced in the pipeline.
* ```output_directory```: This will specify where Paando will store the project folder and its contained data on the machine. This can be anywhere, and does not necessarily have to be in the Paando root directory.
* ```ncbi_api_key```: This is where the user can enter their NCBI API key. API keys allow more frequent requests from the NCBI database. More information about NCBI API keys can be found [here](https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/)
* ```local_data_directory``` Tells Paando the directory where a user's local data can be found for assembly 
* ```reference_proteome_path``` **(REQUIRED)**: This will specify where Paando can find the reference proteome file for post-assembly steps. This is required for the chimera removal and generation of coding sequence steps. **This reference proteome must be a .fasta file supplied by the user**. Ideally, it will be a proteome for either the species being assembled, or a closely-related one. More information on obtaining reference proteomes is outlined [here](#reference-proteome)
* ```log_file``` **(REQUIRED)**: This will specify where Paando will create and output its log file for the most recent run.
## [Pipeline]
This section allows the user to specify which steps of the assembly pipeline Paando will perform. The fields in this section correspond to pipeline steps, and are shown in order. If **'true'** is indicated for a given step, Paando will include said step in its assembly process. If **'false'** is indicated, Paando will skip that step. For example, if a user wishes for Paando to skip the filtration of foreign sequences performed by Kraken2, they can edit their configuration file by specifying 'false' after the equality sign in the 'filter_foreign_reads' field.
## [Local files]
If the user has local sequence data for which they want to assemble a transcriptome, they must specify the names of the .FASTQ files here. Do not forget to specify the directory in which these files can be found. **This section should contain filenames only, and not include their paths**. Individual sequence runs should be specified line-wise. The format for local file specification is shown below:
* **For single-end data:** Write **ONLY** the name of your local sequence file
* **For paired-end data:** Write the name of the forward end file and the name of the reverse end file, separated by a single space.

## [SRA accessions]
Paando allows the use of NCBI short-read run data, accessible by numbers such as *SRR21719547*. These can be obtained [here](https://www.ncbi.nlm.nih.gov/sra). This section specifies which online SRA runs Paando will retrieve raw short-read data for assembly. The accession numbers should be formatted line-wise, as in the template config file. As an example, the **config.ini** above lists five SRA accessions, all for *Drosophila melanogaster*. When executed, Paando will retrieve the short-read data associated with these accession numbers directly from NCBI and base its assemblies upon them.

## [Assembly groups]
In certain cases, such as when the user has sequence data from several different tissues of an organism, the user may wish to perform a single transcriptome assembly from several SRA runs. Paando allows this multi-SRA assembly, and this section is where the user can define SRA groups for such cases. The user can define however many groups they wish. Groups should be specified line-wise, as shown in the sample **config.ini**. The variable name to the left of the equality sign specifies the file name for the grouped assembly; the comma-separated entries to the right of the equality sign can either be SRA accessions or local .fastq files, and they specify which SRA runs should be grouped together during assembly. In the example shown above, Paando will produce a single, representative transcriptome assembly for the SRA runs with accessions *SRR21719547*, *SRR21719548*, and *SRR21719549*, and will name the assembly **AssemblyFilePrefix.Trinity.fasta**

## [Kraken2 settings]
During one of its preprocessing steps, Paando utilizes a program called [Kraken2](https://github.com/DerrickWood/kraken2) to filter out foreign reads. The last two sections of the config file are concerned with options for this filtration step. This section specifies a few of these:
* ```confidence_threshold```: This will specify the score threshold [0, 1] above which a read will be deemed 'foreign' by Paando and filtered out. A higher value corresponds to a stricter definition of 'foreign', meaning fewer reads will be filtered out. A read's score is determined by the fraction of its number of k-mers that are found in a user-supplied database (described later) out of its total number of k-mers. This is a rather simplistic explanation which does not adequately explain what Kraken2 does, but for the purposes of describing Paando's functionality, it is sufficient.
* ```min_hit_groups```: This will specify the number of groups of overlapping k-mers required for a read to be considered 'foreign' and consequently filtered out. A higher value corresponds to a stricter definition of 'foreign', meaning fewer reads will be filtered out. If the user desires a more thorough explanation of this option, they are encouraged to consult [Kraken2's documentation](https://github.com/DerrickWood/kraken2/wiki/Manual)
* ```db_directory```: This will specify the directory in which Paando can find the Kraken2 databases utilized in the foreign sequence filtration step. More information of Kraken2 databases is described in the next section of this documentation.
## [Kraken2 filter order]
This section is formatted very similarly to [SRA accessions], as a line-wise list. The values on each line correspond to the name (and directory name) of a Kraken2 database to be used in foreign sequence filtration. For example, in the above config template, the names 'archaea', 'bacteria', 'viral', etc. are shown. This will instruct Paando to look in the database directory (db_directory) for folders called 'archaea', 'bacteria', 'viral', etc., which contain the Kraken2 databases used in the filtration step. The order in which these are listed is the order in which filtration will occur. **Many pre-built Kraken2 databases can be downloaded [here](https://benlangmead.github.io/aws-indexes/k2)**. The next section of this documentation also explains how to create them.

## Kraken2 databases
The user can either supply their own Kraken2 databases or build them using Kraken2. It is not expected that a user has their own databases on hand, so a brief step-by-step guide for creating a database is shown here. **NOTE: This is only a very simple subset of [Kraken2's custom database guide](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases). It absolutely does not cover all of Kraken2's database-building options, or do the package any justice. Once again, the user is urged to read more about the Kraken2 project, as it is quite a powerful tool**:
1. From the Paando root directory, navigate to the Kraken2 folder
```
cd external/kraken2-2.1.2/
```
2. Execute the kraken2-build command to generate parameters for a database
```
./kraken2-build --download-library [LIBRARY] --db $DBNAME
```
  * ```$DBNAME``` is what the user would like to name the database (and its directory)
  * ```[LIBRARY]``` is any one of the following options:
    * ```archaea```
    * ```bacteria```
    * ```plasmid```
    * ```viral```
    * ```human```
    * ```fungi```
    * ```plant```
    * ```protozoa```
3. Finally, execute the kraken2-build command to create the database itself
```
./kraken2-build --build --db $DBNAME
```
Following these three steps will allow the user to quickly generate a Kraken2 database for the foreign read removal step of Paando. These databases will be based upon taxonomy information available on NCBI. For most purposes, this will be acceptable. In some special cases, however, a user might wish to build a database from taxonomy information different from that of NCBI. For these cases, please consult Kraken2's [special database guide](https://github.com/DerrickWood/kraken2/wiki/Manual#special-databases).

# Reference proteome

To detect and remove chimera reads, Paando must compare its assembled transcriptome to an external dataset. This is a **user-provided** FASTA reference proteome, the path to which must be specified in the user's configuration (.INI) file. Ideally, the proteome used should be sequenced from the organism for which Paando is assembling the transcriptome. However, In cases where proteomes cannot be obtained for the desired organism, proteomes from closely related organisms should be sufficient.

To maximize Paando's accuracy, the user can obtain several proteome files, combine the sequence data therein into a single, larger file, and utilize the larger file as Paando's reference proteome. This can be done by simply copy-pasting the information, or, via terminal, executing the following command:
```
cat proteome_1.fasta proteome_2.fasta proteome_3.fasta > combined_proteome.fasta
``` 
The above command directs the computer to output the text data from the three proteome files. But instead of printing the data on screen, the output is directed to a new file, 'combined_proteome.fasta'. 

Reference proteomes are available for download from several online databases, such as the following:

- [**UniProt**](https://www.uniprot.org/proteomes?query=*)
- [**Ensembl**](https://useast.ensembl.org/index.html)
- [**European Bioinformatics Institute**](https://ftp.ebi.ac.uk/pub/databases/reference_proteomes/QfO/)