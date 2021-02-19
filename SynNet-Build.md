<p>Once we have the pep files and bed files prepared for the genomes of our interest, we can use <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/SynetBuild-X.sh">SynetBuild</a>&nbsp;to construct the synteny network. This is a bash script that runs pairwise genome comparisons (using Diamond), synteny block detection (MCScanX), and integration of&nbsp;synteny block information into edgelist. After this step, you will have an edgelist of the entire synteny network of the genomes you used.&nbsp;</p>
<p>Steps:</p>
<p>1. Pre-install <a href="https://github.com/bbuchfink/diamond">Diamond </a>and <a href="https://github.com/wyp1125/MCScanx">MCScanX</a>.&nbsp;</p>
<p>2. Fill in the array with species abbreviations at&nbsp;<a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/6510604bd820396cc4861c14bd05d7a6c176e1a4/SynetBuild-X.sh#L70">Line70</a>&nbsp;accroding to the species you have.</p>
<p>3.&nbsp;Usage example: bash SynetBuild-X.sh 6 5 25 10</p>
<p>&nbsp; &nbsp; the four variables are: tophits, -s, -m, -threads</p>
<p>&nbsp; &nbsp; tophits (k or b): number of target sequences for each query sequence to keep from Diamond blast.</p>
<p>&nbsp; &nbsp; -s: number of anchors to call a synteny block in MCScanX, default is 5, okay for angiosperms.</p>
<p>&nbsp; &nbsp; -m: number of genes upstream and downstream to search for anchors, default is 25. Lower this value for a stricter detection.</p>
<p>&nbsp; &nbsp; -threads: this is used for both Diamond and MCScanX. No need to set this super high, 10-30 is already quite good, depending on your CPU.</p>
<p>If you are interested, below is a parameter testing for mammalian (A,B) and angiosperm (C,D) genomes.&nbsp;</p>
<p><a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/FigureS1-2.jpg?raw=true"><img src="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/FigureS1-2.jpg?raw=true" alt="parameter testing" width="584" height="399" /></a></p>
<p>One it's done, you will have a final file named like "SynNet-k5s5m25" under the folder the pipeline created.&nbsp;</p>
<p>This file is a 4-column text file, which actually is the edgelist of the constructed network.&nbsp; I often treat this as the synteny network database. The header may look like this:&nbsp;</p>
<p>Alyr0-0b 936.0 AlyrAL1G19310 AlyrAL1G65100<br />Alyr0-1b 936.0 AlyrAL1G19350 AlyrAL1G65150<br />Alyr0-2b 936.0 AlyrAL1G19400 AlyrAL1G65290<br />Alyr0-3b 936.0 AlyrAL1G19420 AlyrAL1G65430<br />Alyr0-4b 936.0 AlyrAL1G19430 AlyrAL1G65470<br />......</p>
<p>&nbsp;</p>
<p>In the 1st column,&nbsp;Alyr0 stands for the Block ID.&nbsp;Alyr0-0b is the first gene within this block ID. The 2rd column 936.0 is the block score. Genes from the same Block ID will have the same block score. The 3rd and 4th columns&nbsp; stand for the syntenic anchor pair.&nbsp;</p>
<p>&nbsp;</p>
<p>Till now,&nbsp; synteny network construction was done, which belong to the upstream part of the analysis.&nbsp;Downstream analysis and applications can be highly dynamic.&nbsp;For example you can..</p>
<p>1. Filter the edgelist of your interested genes/ gene family, and analyze the sub-networks.&nbsp;</p>
<p>2. Cluster the entire network, and analyze the patterns of the resulting clusters.</p>
<p>3. Build phylogeny based on synteny clusters.&nbsp;</p>
<p>&nbsp;</p>
<p>We'll touch upon these in next chapters.&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>