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

ARGUMENTS:

  [COMMAND]
    preprocess       Performs pre-assembly steps only
    assemble         Performs de novo assembly step only
    postprocess      Performs post-assembly steps only
    all (default)    Performs all steps in pipeline

  -cfg, --config     Specifies path to configuration file (REQUIRED)
  -t,   --threads    Specifies number of threads/CPU cores to employ
  -r,   --ram        Specifies ammount of memory/RAM (GB) to dedicate
  -m,   --multi      Perform assembly from multiple SRA runs
  -h,   --help       Displays this help screen
```
# Explanation of arguments and flags
* **[COMMAND]**: Specifies which steps in the pipeline will be performed. This argument can be one of four options
  * **preprocess** tells Paando to perform all steps up to, but not including, assembly. These are, in order: quality analysis, error correction, trimming of adapter sequences, filtration of foreign reads, and removal of over-represented reads.
  * **assemble** tells Paando to perform only the *de novo* assembly step. Optionally, the user can include the '--multi' flag, which instructs Paando to perform a combined assembly from all read runs sharing the same organism name.
  * **postprocess** tells Paando to perform all steps following *de novo* assembly. These are, in order: removal of chimeric transcripts, clustering and removal of redundant transcripts, and finally the output of coding sequences and their translated products.
  * **all (default)** tells Paando to perform all of the above commands in sequence, beginning with data retrieval from NCBI and ending with generation of coding sequences and their protein products. If the **[COMMAND]** argument is left blank, this is the Paando will perform.

* **-cfg / --config** (REQUIRED): This argument should be followed by the path to a config file that specifies options for Paando. A template config file is included with the current build. The config file is explained in detail farther down this page.

* **-t / --threads**: This argument should be followed by the number of threads the user would like to dedicate towards the Paando run. If not invoked, only one thread will be used. However, as many of the contained programs can be CPU-heavy, a one-thread Paando run could take a very long time. For more complex data, users might want to dedicate **at least 8 threads** to get reasonable runtimes.

* **-r / --ram**: This argument should be followed by the amount of RAM (in gigabytes) the user would like to dedicate towards the Paando run. If not invoked, only one gigabyte will be used. Again, many of the contained programs run far faster when given more RAM to work with. Especially for more complex data, users might want to dedicate **at least 8 GB of RAM** to get reasonable runtimes.

* **-m / --multi**: This flag should only be used if the user is running the **assemble** or **all (or leaving blank)** command. It will inform Paando that only one assembly should be performed for all short read runs sharing an organism name. For example, if five separate read files exist for *Drosophila melanogaster* and '--multi' is invoked, Paando will use all five read files to generate a single, representative *de novo* assembly for that organism. If not invoked, Paando will treat them separately, and perform five independent assemblies.

* **-h / --help**: This flag will simply display the above-shown help screen.

# The config file

To enable easy terminal-based execution, Paando utilizes an INI config file for many of its more granular options. A template config file, **config.ini**, is included with Paando. The options contained within the config file are discussed here.

The template config file looks like this:
```
[General]
project_name = project
output_directory = ./
ncbi_api_key = 
stop_after_preprocess = false
stop_after_assembly = false
use_local_data = false
local_data_directory = 
reference_proteome_path = 

[SRA accessions]
SRR21719547
SRR21719548
SRR21719549
SRR21719550
SRR21719551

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
## General
## SRA accessions
## Kraken2 settings
## Kraken filter order