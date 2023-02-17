# What is Paando?

Paando a tool that enables the automatic assembly of de novo transcriptomes for non-model organisms.

Through the collation of several external packages and the leveraging of C++ data streaming performance, Paando streamlines the necessary pre-processing, quality control, assembly, and post-assembly steps, allowing a ‘hands-off’ assembly process without loss to versatility.

# External packages

Paando employs a variety of powerful third-party tools in its pipeline. The user is encouraged to learn about these packages individually on their own time. These are listed below:

* **[Rcorrector](https://github.com/mourisl/Rcorrector)**
  * Song, L., Florea, L. Rcorrector: efficient and accurate error correction for Illumina RNA-seq reads. GigaSci 4, 48 (2015). https://doi.org/10.1186/s13742-015-0089-y
* **[Trimmomatic](https://github.com/timflutre/trimmomatic)**
  * 