<p>Sometimes we may want to add new genomes to the network, in such cases we can use the <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/SynetAdding.sh">SynetAdding </a>script. The following lines needed to be changed accordingly.&nbsp;</p>
<p><a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/57c0cd4591e15e424eec32f3f87f685c58b38a83/SynetAdding.sh#L44">Line44</a>: Path to existing diamond databases (of your previous genomes)</p>
<p><a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/57c0cd4591e15e424eec32f3f87f685c58b38a83/SynetAdding.sh#L46">Line46</a>: Path to the pep and bed files, which contains your previous genomes and the newly-added genomes</p>
<p><a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/57c0cd4591e15e424eec32f3f87f685c58b38a83/SynetAdding.sh#L78">Line78</a> (total species), <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/57c0cd4591e15e424eec32f3f87f685c58b38a83/SynetAdding.sh#L80">Line80 </a>(previous ones), <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/57c0cd4591e15e424eec32f3f87f685c58b38a83/SynetAdding.sh#L82">Line82 </a>(newly added ones ): These are three arrays you have to define.</p>
<p>&nbsp;</p>
<p>To run the script: bash SynetAdding.sh 6 5 25 10</p>
<p>When it's done, extra synteny blocks(*.collinearity) will be included in a folder named 'AddedBlocks'.</p>
<p>You can run enter the folder and run 'bash <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/MergeBlocks.sh">Mergeblocks.sh</a> ./'</p>
<p>Note that what you now have is only the added relations from the new genomes. You have to combine this edgelist with your previous network (edgelist) before further analysis.&nbsp;</p>
<p>To remove certain genome(s) from the network, you can actually do this by re-combining the collinearity files (using Mergeblocks.sh) after removing all the collinearity files related to the unwanted genome(s).</p>
<p>&nbsp;</p>
<p>&nbsp;</p>