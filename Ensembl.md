1. What sort of data is it? What sort of information does it offer us?
* Ensembl provides gene annotation including genome-wide determination of transcripts. Gene annotation for selected species like human, mouse and rat include manual curation. Also, Ensembl imports annotation from  FlyBase, WormBase and SGD.

2. When and where was is published?
* Ensembl gene annotation has been publicly available since the last GRCh38 genebuild (December 2013). In the current release, there is a joint gene set based on the merge between the automatic annotation from Ensembl and the manually curated annotation from Havana. 

3. Is this annotation set updated regularly or is it a static source?
* Ensembl is updated regularly every 3 months with new data. However, not every species has sufficient new data to warrant an update for each release.

4. Where can I find this data?
* The data can be downloaded directly from their [[website | http://uswest.ensembl.org/info/data/ftp/index.html]].

5. How is the data formatted and released? Does it exist in some sort of standard file format?
* The data is formatted and released in Ensembl Multi Format (EMF) flatfile dumps. They are alignments of resequencing data and dump of whole-genome multiple alignments for several species. The files are in the ensembl_compara database which will be found in the mysql directory.

6. What identifiers are associated with these annotations?
* All genes, transcripts, translations and exons are assigned stable identifiers.  Stable identifiers have versions that are incremented when the sequence or coordinates of an exon, transcript or gene has been updated. There are cross-referencing to the HGNC, RefSeq,  UCSC, OMIM , CCDS, UniProt, ENA and other external databases. 
