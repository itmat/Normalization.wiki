# **PORT**: Pipeline of RNA-Seq Transformations
PORT is a resampling based read-level normalization and quantification pipeline for RNA-Seq differential expression analysis.


----
### _About PORT_


Unlike most existing RNA-Seq processing pipelines, PORT normalizes first and performs quantification on the normalized reads. PORT’s normalization approach addresses each identified normalization factor systematically, rather than treating normalization as a global problem that can be dealt with as a single factor. Here’s a list of normalization factors PORT address that vary between samples:

-	Total read count
-	Ribosomal content
-	Fragment length
-	Mitochondrial content
-	Proportion of multi-mappers 
-	Sense vs. anti-sense transcription
-	Very highly expressed and variable features*
-	Proportion of gene-mappers _(Gene level normalization)_
-	Percent exon to non-exon signal _(Exon-Intron-Junction level normalization)_
-	Proportion of intergenic to intronic signal _(Exon-Intron-Junction level normalization)_
-	Proportion of one-exon/intron to multi-exon/intron mappers _(Exon-Intron-Junction level normalization)_

   >\* features: gene, exon, introns


PORT offers two types of normalization: **GENE** and **EXON-INTRON-JUNCTION** level normalization. It uses resampling to equalize different categories of reads across all samples independently and then merges them together into a final set of reads. 

<p align="center"> 
<br><br>PORT Flowchart<br><br>
<img src="http://itmat.data.s3.amazonaws.com/PORT/PORT_for_paper17.small.png">
</p>

----
next: [Getting started](https://github.com/itmat/Normalization/wiki/Getting-started)
