<p> After <a href="https://github.com/zhaotao1987/SynNet-Pipeline/wiki/SynNet-Build">SynNet-Build</a>, we obtained a synteny network edgelist. The header looks like this:</p>
<p>Alyr0-0b 936.0 AlyrAL1G19310 AlyrAL1G65100<br />Alyr0-1b 936.0 AlyrAL1G19350 AlyrAL1G65150<br />Alyr0-2b 936.0 AlyrAL1G19400 AlyrAL1G65290<br />Alyr0-3b 936.0 AlyrAL1G19420 AlyrAL1G65430<br />Alyr0-4b 936.0 AlyrAL1G19430 AlyrAL1G65470</p>
<p>Such a format (of network edgelist) can be imported and visualized as nodes in certain tools (e.g. Cytoscape, Gephi) or packages (e.g. igraph, networkx). However, depending on the number of genomes being used, the constructed network is usually too big to visualize directly in abovementioned tools .&nbsp;Thus clustering is a crucial step for further synteny network analysis. Different methods of network clustering (e.g. Girvan-Newman, Clauset-Newman-Moore, MCL, and walktrap, etc.) report quite different clusters. Empirically, the infomap algorithm is recommended for clustering synteny network data. </p>
<p> K-cliques can also be a nice alternative, depending on the purpose of the analysis. This aspect actually deserve further discussion and exploration if you are interested. Here, we use infomap complemented in igrah (R package). We extract the last two columns from the synteny network constructed, and use the script <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/infomap.r">infomap.r</a> to cluster the network.&nbsp;</p>
<p>Usage example: 'Rscript infomap.r&nbsp;SynNet-k6s5m25_2cols SynNet-k6s5m25_2cols_infoclusters'</p>
<p>We will have a two-column output file looks like this:</p>
<p>names mem<br />AlyrAL1G19310 2228<br />AlyrAL1G19350 1094<br />AlyrAL1G19400 835<br />AlyrAL1G19420 3456<br />AlyrAL1G19430 1614<br />AlyrAL1G19480 2227<br />AlyrAL1G19600 3040<br />AlyrAL1G19650 3039<br />AlyrAL1G19680 4254</p>
<p>The result just tells you which clusters the nodes belong to, you could sort the 2nd column and summarize cluster sizes, etc. You maybe also interested what clusters contain what species. Such an analysis is called phylogenomic profiling. Use the script <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/Phylogenomic_Profiling.r">Phylogenomic_Profiling.r</a> for such a target.&nbsp;</p>
<p>Usage example: 'Rscript Phylogenomic_Profiling.r SynNet-k6s5m25_2cols_infoclusters SynNet-k6s5m25_2cols_infoclusters_profiled SynNet-k6s5m25_2cols_infoclusters_profiled_clustered'</p>
<p>Now you've got each cluster profiled by #nodes in each species.</p>
<p>In the script, we use the jaccard distances and ward.D to cluster the patterns from all the clusters.&nbsp;The script also represent you a profiling figure made by the r package 'pheatmap'.&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
