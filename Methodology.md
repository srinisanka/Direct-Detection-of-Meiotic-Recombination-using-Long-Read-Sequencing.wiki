<html>
<body>
<!--StartFragment--><p dir="ltr"><strong>Data.</strong> The sequencing data and the reference genomes were generated and provided by my supervisor's research group.</p>

<div dir="ltr">
Species | Technology | Samples
-- | -- | --
Lemon sole (Microstomus kitt) | Oxford Nanopore | sperm (haploid) and gill (diploid, used as a somatic control)
European plaice (Pleuronectes platessa) | PacBio HiFi | sperm and gill 

</div>

<p dir="ltr"><strong>Preprocessing.</strong> Reads from different sequencing runs were concatenated. No extra base-calling, trimming or read-level quality filtering was done before alignment, and the work assumed the instrument's own filtering had already been applied.</p>

<p dir="ltr"><strong>Alignment.</strong> minimap2 against each species' reference genome (<code dir="ltr">map-ont</code> for Nanopore, <code dir="ltr">map-hifi</code> for HiFi), then SAMtools for sorting, indexing and mapping statistics.</p>

<p dir="ltr"><strong>SNP calling and filtering.</strong> FreeBayes per contig, concatenated into one VCF per species. Only SNPs were kept. Because sperm are haploid, heterozygous calls are errors, so SNPs were filtered on allele balance (0.4 to 0.6), and clustered SNPs were removed with a sliding window (GATK4 and custom scripts).</p>

<p dir="ltr"><strong>Phasing and crossover detection.</strong> LongPhase phased the SNPs and tagged each read with its haplotype. Custom Python scripts then found places where consecutive SNPs on a read switch haplotype and summarised them.</p>

<p dir="ltr"><strong>Filtering of events.</strong></p>

<ul dir="ltr">
<li>Breakpoints found in both sperm and gill were removed as artefacts (gill is non-meiotic).</li>
<li>Regions with depth below 0.5x or above 2x the median were removed.</li>
<li>Breakpoints with a haplotype-error score above 0.05 were removed.</li>
<li>Only reads with mapping quality of at least 40 were kept.</li>
<li>The remaining events were checked by eye in IGV.</li>
</ul>

<p dir="ltr"><strong>Recombination landscapes.</strong> Events per megabase in non-overlapping 200 kb windows, plotted per contig (contigs over 1 Mb; the top 30 for lemon sole, whose assembly is fragmented).</p>

<p dir="ltr"><strong>Motif analysis.</strong> Sequences around events were extracted with bedtools and tested for enriched motifs with XSTREME/STREME from the MEME suite.</p><!--EndFragment-->
</body>
</html>