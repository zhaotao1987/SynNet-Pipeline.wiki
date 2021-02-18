Believe it or not, preparing genomes for the pipeline usually can take quite some efforts. 
Once the genomes are ready, you are half-done.
<p>1. Check what's available<br>
plaBi gives you a nice up-to-date view of what has been published <br>
[aa](https://www.plabipd.de/portal/web/guest/angiosperm-phylogenetic-view) <br>
<br>
2. Resources<br>
Genomes can be downloaded from public repositories such as [Phytozome](https://phytozome.jgi.doe.gov/pz/portal.html), 
[CoGe](https://genomevolution.org/CoGe/), [GigaDB](http://gigadb.org/), [NCBI](https://www.ncbi.nlm.nih.gov/genome/browse/#), [PALZA](https://bioinformatics.psb.ugent.be/plaza/), and [Ensembl](http://plants.ensembl.org/index.html). <br>
<br>
3. Download<br>
Required files: Sequences (either pep or cds) of all predicted genes in fasta format. <br>
                GFF file<br>
<br>
4. Process<br>
**Shorten the gene names and add unique identifiers**<br>
When we first downloaded the original fasta sequences, we'll see that gene names can be named in all kinds of different fashions.</p>
For example</p>

>Aradu.20JM2 genotype-assembly-annot=V14167.a1.M1
>....
>Aradu.DSK8P genotype-assembly-annot=V14167.a1.M1
>.....
>Aradu.7K5LY genotype-assembly-annot=V14167.a1.M1

or 
`>DTZ79_01g11390`
`...`
`>DTZ79_03g02930`
`...`

or
`>AT1G01010.1 | NAC domain containing protein 1 | Chr1:3760-5630 FORWARD LENGTH=429 | 201606`
`....`
`>AT1G01020.2 | ARV1 family protein | Chr1:7315-8666 REVERSE LENGTH=191 | 201606`
`.....`

or 
`>Bv1_000010_iiuw.t1 cDNAEvidence=100`
`....`
`>Bv1_000040_cpku.t1 cDNAEvidence=88.9`
`...`




Before synteny network construction, the first step is to come up with a meaningful species list. 
With your research question in mind, you have to decide the range to perform the analysis. 
For example, you may want to check the evolution of some genes across land plants, or within a certain plant family. I'm a plant person, so I just use plant for examples. 
Next, you will have to check the availability of the genome resources. 

For comparative microsynteny analysis using synteny network

genome can be downloaded from ..