# Quick Start

If not utilizing a pre-compiled release, Semblans must be built and installed by running the **install.sh** script in its root folder.

Following installation, Semblans can be executed by running the 'semblans' binary located in **bin** following installation. A typical semblans execution might look like:
* For quick mode:
```
semblans --left path/to/leftReads.fq --right path/to/rightReads.fq --kraken-db path/to/db/ --output path/to/output/folder/ --ref-proteome path/to/refProt.fa --threads 16 --ram 80
```
* For advanced mode:
```
semblans --config path/to/config.ini --threads 16 --ram 80
```
If executed without any arguments, or with the '--help' argument, the user will be greeted with the following explanation of basic usage:
```

                            |     |                     
      __|   _ \  __ `__ \   __ \  |   _` |  __ \    __| 
    \__ \   __/  |   |   |  |   | |  (   |  |   | \__ \ 
    ____/ \___| _|  _|  _| _.__/ _| \__,_| _|  _| ____/ 

      ───────────────────────────────────────────────

      A C++ package enabling the bulk retrieval,
      assembly, and analysis of de novo transcriptomes
      from multiple individuals

      ───────────────────────────────────────────────

USAGE:

  semblans [--help/-h] [COMMAND] [--config/-cfg]
           [--threads/-t] [--ram/-r] [--retain/-f]
           [--verbose/-v]

ARGUMENTS:

  [COMMAND]
    preprocess           Performs pre-assembly steps only
    assemble             Performs de novo assembly step only
    postprocess          Performs post-assembly steps only
    all (default)        Performs all steps in pipeline

  [MODE]
  -1/-2, --left/--right  Specifies simple mode.
                         Path to left/right read FASTQ(s) should follow the corresponding flags.
                         To specify multiple pairs of files, separate file paths with commas
  -od, --output          Specifies path to where Semblans should place output files.
                         Directory must already exist
  -kdb, --kraken-db      Specifies which Kraken databases to use during removal of foreign reads.
                         To specify multiple databases, separate their paths with commas.
                         If omitted, Semblans will skip foreign read filtration.
  -rp, --ref-proteome    Specifies the reference proteome Semblans will use for
                         chimera detection and coding sequence prediction.
                         Only used during postprocessing.

  -cfg, --config         Specifies config file mode.
                         Path to config file should follow this argument

  [FLAGS]
  -t,   --threads        Specifies number of threads/CPU cores to employ
  -r,   --ram            Specifies ammount of memory/RAM (GB) to dedicate
  -f,   --retain         Prevents deletion of intermediate files in pipeline
  -v,   --verbose        Prints all output from Semblans and sub-programs
  -h,   --help           Displays this help screen

```
# Explanation of arguments and flags
* ```[COMMAND]```: Specifies which steps in the pipeline will be performed. This argument can be one of four options
  * ```preprocess``` tells Semblans to perform all steps up to, but not including, assembly. These are, in order: quality analysis, error correction, trimming of adapter sequences, filtration of foreign reads, and removal of over-represented reads.
  * ```assemble``` tells Semblans to perform only the *de novo* assembly step.
  * ```postprocess``` tells Semblans to perform all steps following *de novo* assembly. These are, in order: removal of chimeric transcripts, clustering and removal of redundant transcripts, and finally the output of coding sequences and their translated products.
  * ```all``` **(default)** tells Semblans to perform all of the above commands in sequence, beginning with data retrieval from NCBI and ending with generation of coding sequences and their protein products. If the **[COMMAND]** argument is left blank, this is the command Semblans will perform.

* ```-1, -2 / --left, --right```: Tells Semblans to run in quick mode, without any config file. These arguments should be followed by the paths to the corresponding forward-/reverse-ended FASTQ(s). If specifying multiple runs, separate file paths by commas, no spaces **(Ex: --left /path/to/reads1_1.fq,/path/to/reads2_1.fq,... --right /path/to/reads1_2.fq,/path/to/reads2_2.fq,...)**

* ```-od / --output```: Tells Semblans which directory will store output files. This argument should be followed by the path to the directory where the user wishes output data to be stored. This path must already exist.

* ```-kdb / --kraken-db```: Tells Semblans which Kraken databases to use during foreign sequence removal. **Note that these databases specify what Semblans REMOVES, not what it RETAINS. For example, if the user specifies a Kraken database for plants, Semblans will filter out all reads recognized as plant.** This argument should be followed by the path to the desired Kraken database. If specifying multiple databases, separate file paths by commas, no spaces **(Ex: --kraken-db /path/to/kraken_db1/,/path/to/kraken_db2/,/path/to/kraken_db3/...)**

* ```-rp / --ref-proteome```: Tells Semblans which reference proteome to use for chimera detection and coding region prediction. This argument should be followed by the path to the desired reference proteome.

* ```-cfg / --config```: Tells Semblans to run based on settings from config file. This argument should be followed by the path to a config file that specifies options for Semblans. A template config file is included with the current build. The config file is explained in detail farther down this page.

* ```-t / --threads```: This argument should be followed by the number of threads the user would like to dedicate towards the Semblans run. If not invoked, only one thread will be used. However, as many of the contained programs can be CPU-heavy, a one-thread Semblans run could take a very long time. For more complex data, users might want to dedicate **at least 8 threads** to get reasonable runtimes.

* ```-r / --ram```: This argument should be followed by the amount of RAM (in gigabytes) the user would like to dedicate towards the Semblans run. If not invoked, only one gigabyte will be used. **Users should dedicate at least as much RAM as the size of their largest raw reads input file.**

* ```-f / --retain-intermediates```: This flag tells Semblans whether to keep or discard intermediate files in the assembly pipeline. If included, Semblans will not delete any intermediates. By default, all intermediate files are deleted for space-saving purposes.

* ```-v / --verbose```: This flag will enable verbose output from Semblans, allowing output from all subprograms to be visible during runtime. By default, Semblans will mask the output of subprograms, instead only writing it to a run's log file.

* ```-h / --help```: This flag will simply display the above-shown help screen.

# Quick mode (No config file)

If the user runs Semblans with the ```--left``` and ```--right``` flags, the pipeline will run with a set of default settings. These were chosen to produce robust assemblies for most organisms, and generally favor read quality over read quantity. In other words, they impose a fairly strict criteria during read cleaning, erring on the aggressive side when filtering them. If the user data has a limited number of reads, they may want to adjust the settings to be more tolerant via use of a configuration file (Advanced Mode). If the input data has a sufficient number of reads/spots (>20M), default settings should not cause issues. The default set is defined as follows (For more information on these parameters, read about them in the section for Advanced Mode):
* Every step of the pipeline runs, except final annotation
* **Error correction (Rcorrector) settings:**
    * kmer_length: 23
    * max_corrections_per_kmer_window: 4
    * weak_kmer_proportion_threshold: 0.95
* **Adapter trimming (Trimmomatic) settings:**
    * adapter_seqs: Truseq_all
    * max_allowed_seed_mismatch: 2
    * min_score_paired: 30
    * min_score_single: 10
    * sliding_window_size: 4
    * sliding_window_min_quality: 5
    * min_quality_leading: 5
    * min_quality_trailing: 5
    * min_read_length: 25
    * cut_number_bp_from_front: 0
* **Foreign sequence removal (Kraken2) settings:**
    * confidence_threshold: 0.2
    * min_base_quality: 0
    * min_hit_groups: 2
    * save_foreign_reads: true
* **Alignment (Diamond/BLAST) settings:**
    * use_blast_instead_of_diamond: false
    * blastx_max_evalue: 0.001
    * blastx_max_target_seqs: 25
    * blastp_max_evalue: 10
    * blastp_max_target_seqs: 1


# Advanced mode (The config file)
If users want more control over the settings Semblans utilizes for subprograms, they can run Semblans in Advanced Mode. To do so, use the ```--config``` flag instead of ```--left / --right```, and supply the path to a Semblans .INI file containing desired settings. A template config file, **config.ini**, is included in the Semblans installation. The options contained within this config file are discussed here.

The template config file looks like this:
```
[General]
project_name = project
output_directory = ./
ncbi_api_key = 
reference_proteome_path = 
log_file = 
assemble_seqs_of_interest =
assemble_other_seqs =
assemble_all_seqs = true
serial_processing = false

[Sequences of interest]
# path/to/sequence_fasta_1.fa
# path/to/sequence_fasta_2.fa

[Pipeline]
pre_quality_check = true
error_correction = true
trim_adapter_seqs = true
filter_foreign_reads = true
remove_overrepresented = true
remove_chimera_reads = true
cluster_filtering = true
annotate_transcripts = false

[Local files]
# /path/to/Local_single_end.fq
# /path/to/Local_paired_end_1.fq /path/to/Local_paired_end_2.fq

[SRA accessions]
# SRR21719547
# SRR21719548
# SRR21719549
# SRR21719550
# SRR21719551

[Assembly groups]
# AssemblyFilePrefix = SRR21719547, SRR21719548, SRR21719549

[Rcorrector settings]
kmer_length = 23
max_corrections_per_kmer_window = 4
weak_kmer_proportion_threshold = 0.95

[Trimmomatic settings]
adapter_seqs = Truseq_all
max_allowed_seed_mismatch = 2
min_score_paired = 30
min_score_single = 10
sliding_window_size = 4 
sliding_window_min_quality = 5
min_quality_leading = 5
min_quality_trailing = 5
min_read_length = 25
cut_number_bp_from_front = 0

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

[Alignment settings]
use_blast_instead_of_diamond = false
blastx_max_evalue = 0.001
blastx_max_target_seqs = 25
blastp_max_evalue = 10
blastp_max_target_seqs = 1

[STAR settings]
max_maps_per_read = 10
```
The file is subdivided into several sections, the options within which are described below in detail:
## [General]
This section in the config file contains mostly high-level options for running Semblans. In order, these are explained here:
* ```project_name```: This will specify the name of the directory in which the Semblans execution will store all input and output files produced in the pipeline.
* ```output_directory```: This will specify where Semblans will store the project folder and its contained data on the machine. This can be anywhere, and does not necessarily have to be in the Semblans root directory.
* ```ncbi_api_key```: This is where the user can enter their NCBI API key. API keys allow more frequent requests from the NCBI database. More information about NCBI API keys can be found [here](https://ncbiinsights.ncbi.nlm.nih.gov/2017/11/02/new-api-keys-for-the-e-utilities/)
* ```local_data_directory``` Tells Semblans the directory where a user's local data can be found for assembly 
* ```reference_proteome_path``` **(REQUIRED)**: This will specify where Semblans can find the reference proteome file for post-assembly steps. This is required for the chimera removal and generation of coding sequence steps. **This reference proteome must be a .fasta file supplied by the user**. Ideally, it will be a proteome for either the species being assembled, or a closely-related one. More information on obtaining reference proteomes is outlined [here](#reference-proteome)
* ```log_file``` **(REQUIRED)**: This will specify where Semblans will create and output its log file for the most recent run.
* ```assemble_seqs_of_interest```: This logical option tells Semblans whether to perform selective assembly with the reads that align closely with the provided sequence data specified in **seqs_of_interest**. If *true*, Semblans will perform a separate *de-novo* assembly for only the reads that align. If *false*, Semblans will not perform this separate assembly.
* ```assemble_other_seqs```: This logical option tells Semblans whether to perform selective assembly with the reads that do not align with the provided sequence data specified in **seqs_of_interest**. If *true*, Semblans will perform a separate *de-novo* assembly for only the reads that do not align. If *false*, Semblans will not perform this separate assembly.
* ```assemble_all_seqs```: This logical option tells Semblans whether to perform a global *de novo* assembly using all reads, regardless of whether they align to the provided sequence data. **The user should enter 'true' if they wish to perform global de novo assembly, regardless of whether sequences of interest have been defined.**
* ```serial_processing```: This logical options tells Semblans whether to perform complete assemblies of the input data in series (completely assembling one before moving on to the next). By default, Semblans will perform a given step on all SRA runs before proceeding to the next step
## [Sequence of interest]
This section corresponds to the 'assemble_seqs_of_interest', and 'assemble_other_seqs' options in the previous section. This is where the user can specify paths to the FASTA files containing their "sequences of interest". Depending on their settings for these in the prior section, Semblans will attempt to map reads for each SRA run to these FASTAs and extract reads with high similarity for separate assembly. FASTA file paths should be specified line-wise.
* **Example**: a user wishes to run Semblans on an SRA run for *Arabidopsis thaliana*, but only wishes to assemble its chloroplast transcripts. They should specify the path to a reference chloroplast FASTA file here, specify **true** for 'assembly_seqs_of_interest' in the [General] section (telling Semblans to assemble the chloroplast reads separately), and then specify **false** for both the 'assemble_other_seqs' and 'assemble_all_seqs' options (telling Semblans to not assemble non-chloroplast reads, and not assemble all reads in the SRA run, respectively).
## [Pipeline]
This section allows the user to specify which steps of the assembly pipeline Semblans will perform. The fields in this section correspond to pipeline steps, and are shown in order. If **'true'** is indicated for a given step, Semblans will include said step in its assembly process. If **'false'** is indicated, Semblans will skip that step. For example, if a user wishes for Semblans to skip the filtration of foreign sequences performed by Kraken2, they can edit their configuration file by specifying 'false' after the equality sign in the 'filter_foreign_reads' field.
## [Local files]
If the user has local sequence data for which they want to assemble a transcriptome, they must specify the names of the .FASTQ files here. Do not forget to specify the directory in which these files can be found. **This section should contain filenames only, and not include their paths**. Individual sequence runs should be specified line-wise. The format for local file specification is shown below:
* **For single-end data:** Write **ONLY** the name of your local sequence file
* **For paired-end data:** Write the name of the forward end file and the name of the reverse end file, separated by a single space.

## [SRA accessions]
Semblans allows the use of NCBI short-read run data, accessible by numbers such as *SRR21719547*. These can be obtained [here](https://www.ncbi.nlm.nih.gov/sra). This section specifies which online SRA runs Semblans will retrieve raw short-read data for assembly. The accession numbers should be formatted line-wise, as in the template config file. As an example, the **config.ini** above lists five SRA accessions, all for *Drosophila melanogaster*. When executed, Semblans will retrieve the short-read data associated with these accession numbers directly from NCBI and base its assemblies upon them.

## [Assembly groups]
In certain cases, such as when the user has sequence data from several different tissues of an organism, the user may wish to perform a single transcriptome assembly from several SRA runs. Semblans allows this multi-SRA assembly, and this section is where the user can define SRA groups for such cases. The user can define however many groups they wish. Groups should be specified line-wise, as shown in the sample **config.ini**. The variable name to the left of the equality sign specifies the file name for the grouped assembly; the comma-separated entries to the right of the equality sign can either be SRA accessions or local .fastq files, and they specify which SRA runs should be grouped together during assembly. In the example shown above, Semblans will produce a single, representative transcriptome assembly for the SRA runs with accessions *SRR21719547*, *SRR21719548*, and *SRR21719549*, and will name the assembly **AssemblyFilePrefix.Trinity.fasta**

## [Rcorrector settings]
The first data cleaning step performed by Semblans is base pair error correction, utilizing a program called [Rcorrector](https://github.com/mourisl/Rcorrector). This section enables optional, granular settings for Rcorrector's exection:
* ```kmer_length```: This will specify the length of k-mer upon which Rcorrector operates. Longer k-mers can potentially allow for more accurate error correction, but will result in significantly longer run times, as the data becomes more complex.
* ```max_corrections_per_kmer_window```: This will specify an upper limit to the number of corrections Rcorrector will perform per k-mer. If specifying longer k-mers, the user may want to experiment with values greater than the default of 4 for this.
* ```weak_kmer_proportion_threshold```: This will specify the proportion of k-mers out of the total that are used to estimate a weak k-mer count threshold. Simplistically, higher values will direct Rcorrector to be more strict about what it determines to be a weakly-supported k-mer. As stated in their documentation, the user may want to utilize lower values for more divergent genomes.

## [Trimmomatic settings]
Following error correction, Semblans utilizes a program called [Trimmomatic](https://github.com/timflutre/trimmomatic) to filter adapter sequence contamination from a set of reads. This section enables optional, granular settings for Trimmomatic's execution:
* ```adapter_seqs```: This will specify the .fa file (relative to Semblans/external/Trimmomatic/adapters/) containing the adapter sequences to be identified and removed.
* ```max_allowed_seed_mismatch```: Before performing a full alignment between a read and adapter sequence, Trimmomatic will perform short 'seed' alignments to determine whether a full alignment should take place. This value specifies an upper limit to the number of allowed mismatches in a seed for a full alignment to be considered. *The maximum value for this is 16*
* ```min_score_paired```: In the case of paired-end reads, Trimmomatic will extend the seed alignment bidirectionally to detect adapter contamination. This value will specify an alignment score threshold between read and adapter that will indicate when clipping occurs. Higher scores will cause Trimmomatic to be more strict and clip less, while lower scores will allow it to be more liberal with trimming.
* ```min_score_single```: Similar to 'min_score_paired', but for single-end reads. After an alignment seed is accepted, identifying part of the single-end read as an adapter sequence, Trimmomatic will extend the alignment. This value will specify a score between read and adapter that will indicate when clipping occurs. Same as before, higher scores cause Trimmomatic to be stricter and clip less, whereas lower scores make it more liberal in trimming.
* ```sliding_window_size```: In addition to adapter-aligned trimming, Trimmomatic will also perform quality-based trimming. To do so, Trimmomatic will view the read through a 'sliding window', trimming the sequence once the window's average quality score falls below a certain threshold. This value will specify the size, in bp, of Trimmomatic's sliding window.
* ```sliding_window_min_quality```: In addition to adapter-aligned trimming, Trimmomatic will also perform quality-based trimming. To do so, Trimmomatic will view the read through a 'sliding window', trimming the sequence once the window's average quality score falls below a certain threshold. This value will specify the window's minimum average quality score to be retained. If the sliding window's average quality falls below this, the read will be clipped.
* ```min_quality_leading```: This will specify the minimum quality for bases at a read's 5' end to be retained. For example, if this value is *5*, and the first base in a read has a score of *4*, it will be removed and the next one will be considered.
* ```min_quality_trailing```: This will specify the minimum quality for bases at a read's 3' end to be retained. For example, if this value is *5*, and the last base in a read has a score of *4*, it will be removed and the one before it will be considered.
* ```min_read_length```: This will specify a minimum length of a read, in bp, for it to be retained following all the trimming operations performed by Trimmomatic. For example, if this value is *25*, and the length of a read following Trimmomatic's adapter and quality trimming is *24*, the read will be discarded from the set.
* ```cut_number_bp_from_front```: This will specify a number of bases that will be trimmed from the 5' end of a read, regardless of their quality or whether they align to an adapter sequence.

## [Kraken2 settings]
During one of its preprocessing steps, Semblans utilizes a program called [Kraken2](https://github.com/DerrickWood/kraken2) to filter out foreign reads. **Note that Kraken databases specify which sequences Semblans REMOVES, not which ones it RETAINS. For example, if the user specifies a Kraken database for plants, they can expect Semblans to filter out the sequences recognized as plant.** This section enables optional, granular settings for the Kraken2's execution:
* ```confidence_threshold```: This will specify the score threshold [0, 1] above which a read will be deemed 'foreign' by Semblans and filtered out. A higher value corresponds to a stricter definition of 'foreign', meaning fewer reads will be filtered out. A read's score is determined by the fraction of its number of k-mers that are found in a user-supplied database (described later) out of its total number of k-mers. This is a rather simplistic explanation which does not adequately explain what Kraken2 does, but for the purposes of describing Semblans' functionality, it is sufficient.
* ```min_hit_groups```: This will specify the number of groups of overlapping k-mers required for a read to be considered 'foreign' and consequently filtered out. A higher value corresponds to a stricter definition of 'foreign', meaning fewer reads will be filtered out. If the user desires a more thorough explanation of this option, they are encouraged to consult [Kraken2's documentation](https://github.com/DerrickWood/kraken2/wiki/Manual)
* ```db_directory```: This will specify the directory in which Semblans can find the Kraken2 databases utilized in the foreign sequence filtration step. More information of Kraken2 databases is described in the next section of this documentation.
## [Kraken2 filter order]
This section is formatted very similarly to [SRA accessions], as a line-wise list. The values on each line correspond to the name (and directory name) of a Kraken2 database to be used in foreign sequence filtration. For example, in the above config template, the names 'archaea', 'bacteria', 'viral', etc. are shown. This will instruct Semblans to look in the database directory (db_directory) for folders called 'archaea', 'bacteria', 'viral', etc., which contain the Kraken2 databases used in the filtration step. **Sequences taxonomically recognized as belonging to a given database are filtered from the read data.** The order in which these are listed is the order in which filtration will occur. **Many pre-built Kraken2 databases can be downloaded [here](https://benlangmead.github.io/aws-indexes/k2)**. The next section of this documentation also explains how to create them.
## [Alignment settings]
A number of postprocessing steps (chimera detection, coding sequence prediction) in the Semblans pipeline involve aligning assembled contigs to a FASTA reference. This section allows the user to tweak settings in the aligner to their needs.
* ```use_blast_instead_of_diamond```: This will tell Semblans to perform all alignments using the native BLAST algorithm. **By default, Semblans uses [Diamond](https://github.com/bbuchfink/diamond), an aligner with significantly faster runtimes for proteins and translated DNA**. If the user instead wishes to use the native BLAST aligner, they should specify 'true' for this option.
* ```blastx_max_evalue```: This will specify the maximum evalue for an alignment hit when performing BLASTX-like alignment, beyond which alignments will not be reported or considered.
* ```blastx_max_target_seqs```: This will specify the maximum allowed number of reported alignments. The number of hits for an alignment job will not exceed this value.
* ```blastp_max_evalue```: This will specify the maximum evalue for an alignment hit when performing BLASTP-like alignment, beyond which alignments will not be reported or considered.
* ```blastp_max_target_seqs```: This will specify the maximum allowed number of reported alignments.
The number of hits for an alignment job will not exceed this value.

## [Kraken2 databases]
The user can either supply their own Kraken2 databases or build them using Kraken2. It is not expected that a user has their own databases on hand, so a brief step-by-step guide for creating a database is shown here. **NOTE: This is only a very simple subset of [Kraken2's custom database guide](https://github.com/DerrickWood/kraken2/wiki/Manual#custom-databases). It absolutely does not cover all of Kraken2's database-building options, or do the package any justice. Once again, the user is urged to read more about the Kraken2 project, as it is quite a powerful tool**:
1. From the Semblans root directory, navigate to the Kraken2 folder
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
Following these three steps will allow the user to quickly generate a Kraken2 database for the foreign read removal step of Semblans. These databases will be based upon taxonomy information available on NCBI. For most purposes, this will be acceptable. In some special cases, however, a user might wish to build a database from taxonomy information different from that of NCBI. For these cases, please consult Kraken2's [special database guide](https://github.com/DerrickWood/kraken2/wiki/Manual#special-databases).

# Reference proteome

To detect and remove chimera reads, Semblans must compare its assembled transcriptome to an external dataset. This is a **user-provided** FASTA reference proteome, the path to which must be specified using the ```--ref-proteome``` flag in terminal for quick mode or in the config INI file for advanced mode. Ideally, the proteome used should be sequenced from the organism for which Semblans is assembling the transcriptome. However, In cases where proteomes cannot be obtained for the desired organism, proteomes from closely related organisms should be sufficient.

Additionally, we have compiled several highly general, kingdom-level reference sets for the postprocess steps. These were compiled from the peptide sequences available through *Ensembl*, and are available for download here:

[**Ensembl animal reference**](https://uofi.app.box.com/s/0rlp6q0u5uvc161mzbdr3c0xoiti63sk)

[**Ensembl plant reference**](https://uofi.app.box.com/s/lvg7x2qrxvg8hfcmue9xv4y9t1rgfb48)

[**Ensembl fungi reference**](https://uofi.box.com/s/qc4nmun4apb0pik5fqxukn4qvn3wm943)

Reference proteomes are available for download from several online databases, such as the following:

- [**UniProt**](https://www.uniprot.org/proteomes?query=*)
- [**Ensembl**](https://useast.ensembl.org/index.html)
- [**Ensembl Plants**](https://plants.ensembl.org/index.html)
- [**Ensembl Fungi**](https://fungi.ensembl.org/index.html)
- [**European Bioinformatics Institute**](https://ftp.ebi.ac.uk/pub/databases/reference_proteomes/QfO/)