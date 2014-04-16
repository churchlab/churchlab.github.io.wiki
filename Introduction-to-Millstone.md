### Deployment

Currently the best way to use Millstone is through Amazon AWS. Using Amazon allows you to avoid the complexity of installing all the dependencies from scratch on your own server, so this should be the quickest and easiest way to deploy for most users. It requires registering an Amazon AWS account. For projects under 50 genomes, a suitable Amazon instance should cost less than 2 dollars per day. It is easy to stop and start an instance when not in use.  Contact us if you’d prefer to deploy your own Millstone instance locally.

We plan to write up a more complete AWS cost-guide in the future.

### Your Data
You really just need two things to use Millstone:

**One or more reference genomes (Genbank or FASTA format)**: If you are using a FASTA genome, you obviously cannot use SNPEff's variant annotation, so we recommend Genbank if it is available. If your genome is on Genbank, Millstone can pull the record straight from NCBI. 

_Note: Millstone is meant for smaller genomes (i.e. not H. sapiens). We use Millstone with E. coli genomes (4.6 MB) but Millstone should work well for most microbial genomes like Saccharomyces. Try larger genomes at your own risk._

**Illumina HiSeq/MiSeq FASTQ Reads for one or more samples**: We've thoroughly tested our pipeline with paired-end data, but single-end should work as well. You need two files per sample, one for read one, and one for read two. Millstone cannot (yet) split on multi-sample barcodes or on interleaved paired-end reads, so you'll have to do that yourself beforehand.

_Note: Extremely high-coverage samples and short fragments with non-overlapping reads might cause difficulties. Try at your own risk. You might consider downsampling or cleaning the reads with a tool like SeqPrep._

### What Millstone can do for you

Millstone 0.5 currently does:
* reference-based read alignment
* SNV calling
* SNV annotation
* alignment and variant visualization
* variant analysis (i.e. searching, comparison, filtering)

In the next few releases, we will add these features: 
* structural variant calling
* genome versioning
* exporting aligned samples as new reference genomes
* designing MAGE and CRISPR oligos

In the forseeable future Millstone will not be able to:
* perform de-novo assembly
* align RNA-seq or CHIP-seq data
* refactor genes or genomes
* make you breakfast

Finally, `0.5` is our first public release of Millstone, and there are bound to be some bugs. Thanks for helping us find them!  Please email them to us at millstonebio@gmail.com. Soon. we'll open up our repo to the public so you'll be able to report issues there directly.