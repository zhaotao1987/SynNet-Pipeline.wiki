<p>Syn-MRL is a way&nbsp;to reconstruct phylogenies based on microsynteny information. It combines&nbsp;synteny network analysis, matrix representation, and maximum likelihood phylogenetic inference. Syn-MRL approach proceeds by encoding phylogenomic synteny pattern profiles, obtained from a clustering of the synteny network , into a binary data matrix. We analyze this data matrix using a standard maximum likelihood (ML) reconstruction program under a binary model (here we use Mk).</p>
<p>Such a process is similar to the MRL (Matrix Representation with Likelihood) supertree method (which uses the same data matrix as Matrix Representation with Parsimony, but with ML-based inference, yielding higher accuracy), except that MRL is based on a set of input trees, in contrast with our synteny matrix, which is based on synteny clusters.&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p><img src="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/Figure-1.jpg?raw=true" alt="" width="1076" height="806" /></p>
<p>&nbsp;To perform such an analysis, we need to binarize all synteny network profiles, and prepare a phylip format matrix for tree inference.&nbsp;</p>
<p>After <a href="https://github.com/zhaotao1987/SynNet-Pipeline/wiki/Phylogenomic-profiling">Phylogenomic-Profiling</a>, we have an output file looks like this:</p>
<p>(for convenience, we call this file <em>clusters_profiled.txt</em>):&nbsp;</p>
<p>&nbsp;Dana Dere Dgri Dism Dmel Domj Dpse Drpe Dsec Dvir Dwil Dyak<br />1 3 3 3 3 3 3 3 3 3 4 3 3<br />2 0 3 3 3 3 3 3 3 3 3 2 3<br />3 2 2 2 2 2 2 2 2 2 2 2 2<br />4 0 3 3 3 3 3 3 3 3 3 3 3<br />5 2 2 2 2 2 2 2 2 2 2 2 2</p>
<p>We use this ouput file as the input to generate the binary data matrix.&nbsp;</p>
<p>Usage: 'Rscript&nbsp;&nbsp;<a href="https://github.com/zhaotao1987/Syn-MRL/blob/master/BinaryDataandTranspose.r">BinaryDataandTranspose.r</a>&nbsp;&nbsp;<em>clusters_profiled.txt 1'&nbsp;&nbsp;</em></p>
<p>Don't forget the number 1, which means to use all the clusters.</p>
<p>Afterwards, you will obtain a file surfixed with '_binary_transposed'. Add #taxa and #columns(which is the number of clusters) in the first row. (See a sample <a href="https://github.com/zhaotao1987/SynNet-Pipeline/blob/master/sample-profiled_size_1_19751_clusters_binary_transposed">here</a>).</p>
<p>This matrix can be used for tree inference, here using IQTREE as example:&nbsp;</p>
<p>iqtree -s binary_transposed_matrix \<br /> -bb 1000 -alrt 1000 -nt 10 -m MK+R+FO -redo -st MORPH</p>
<p>&nbsp;</p>
<p>&nbsp;</p>