The Instalation of Human Genomes is easy. Just calling the following functions:
```
library(GenomeDB)
```
Prior to the download and instalation of genomes and annotations, the user should specify where the database structure will be created (file directory into your system).
```
SetDBdirectory("my/favorite/directory")
```
This will create a directory named 

>/my/favorite/directory/GenomeDB

and all the rest of the files and softwares (see Aligners, ArribaR and RMIXCR)

Then, to install the Human Genome GRCh38 you may run
```
AddHumanGenomes()
```
This function may take time, and it will download the GRCh38 human genome version from ftp://ftp.ensembl.org/pub/release-104/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz and the GTF annotation file from [ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/gencode.v38.annotation.gtf.gz](ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/gencode.v38.annotation.gtf.gz).

This genome-annotation pair is saved as "GRCh38+GENECODE" version in the GenomeDB data base.

If you whant to get the full path to the genome and to the GTF you may call:
```
genome.gtf <- GetGenome(species="Human", version="GRCh38+GENECODE")
file.exists(genome.gtf$fasta)
file.exists(genome.gtf$gtf)
```

If you what to install other genomes you may use:
```
AddGenomes(species = "Human",
                urlFasta = "ftp://ftp.ensembl.org/pub/release-104/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz",
                urlGTF ="ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_38/gencode.v38.annotation.gtf.gz",
                version = "GRCh38+GENECODE"
                )
```