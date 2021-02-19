<p>Once we have the pep files and bed files prepared for the genomes of our interest, we can use <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/SynetBuild-X.sh">SynetBuild</a>&nbsp;to construct the synteny network. This is a bash script that runs pairwise genome comparisons (using Diamond), synteny block detection (MCScanX), and integration of&nbsp;synteny block information into edgelist. After this step, you will have an edgelist of the entire synteny network of the genomes you used.&nbsp;</p>
<p>Steps:</p>
<p>1. Pre-install <a href="https://github.com/bbuchfink/diamond">Diamond </a>and <a href="https://github.com/wyp1125/MCScanx">MCScanX</a>.&nbsp;</p>
<p>2. Fill in the array with species abbreviations at&nbsp;<a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/6510604bd820396cc4861c14bd05d7a6c176e1a4/SynetBuild-X.sh#L70">Line70</a>&nbsp;accroding to the species you have.</p>
<p>3.&nbsp;Usage example: bash SynetBuild-X.sh 6 5 25 10</p>
<p>&nbsp; &nbsp; the four variables are: tophits, -s, -m, -threads</p>
<p>&nbsp; &nbsp; tophits (b): number of target sequences for each query sequence to keep from Diamond blast.</p>
<p>&nbsp; &nbsp; -s: number of anchors to call a synteny block in MCScanX, default is 5, okay for angiosperms.</p>
<p>&nbsp; &nbsp; -m: number of genes upstream and downstream to search for anchors, default is 25. Lower this value for a stricter detection.</p>
<p>&nbsp; &nbsp; -threads: this is used for both Diamond and MCSCanX. No need to set this super high, 10-30 is already quite good, depending on your CPU.</p>
<p>If you are interested, below is a parameter testing for angiosperm and mammalian genomes.&nbsp;</p>
<p><a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/FigureS1-2.jpg?raw=true"><img src="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/FigureS1-2.jpg?raw=true" alt="parameter testing" width="584" height="399" /></a></p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>