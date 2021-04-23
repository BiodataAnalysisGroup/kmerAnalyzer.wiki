# How it works

## General Idea
In order to investigate multiple values of the k parameter and identify a useful set of k-mers that are representative of the input data, our proposed algorithm is based on evaluation trees. Evaluation trees are generic, non-binary trees; in our case, each node corresponds to a single nucleotide and the full path from root to leaf corresponds to a single k-mer that has been located. 

At the beginning of the construction of an evaluation tree, a complete tree is being produced until a depth of four. The main idea of the algorithm is that, for every new k value that is being investigated, new depth nodes are added to the tree that correspond to the k-mers within the dataset, and the procedure is divided into two parts, training and pruning. During the training phase, every node, that corresponds to a k-mer that has been found, is added to the tree and an evaluation method is applied in order to get a metric of how representative each node (and consequently each k-mer) is for the whole data set. During the pruning phase, k-mers with small evaluation scores are being cut off the tree. Taking all these into account, we define a tree structure 
<img src="https://latex.codecogs.com/svg.latex?\small&space; T" title="\small T" /> 
as a pair 
<img src="https://latex.codecogs.com/svg.latex?\small&space; V,E" title="\small V,E" /> 
where 
<img src="https://latex.codecogs.com/svg.latex?\small&space; V" title="\small V" /> 
corresponds to a set of nodes and 
<img src="https://latex.codecogs.com/svg.latex?\small&space; E" title="\small E" /> 
corresponds to a set of edges. Consequently, 
<img src="https://latex.codecogs.com/svg.latex?\small&space; E" title="\small E" /> 
is subset of 
<img src="https://latex.codecogs.com/svg.latex?\small&space; V" title="\small V" /> 
meaning that 
<img src="https://latex.codecogs.com/svg.latex?\small&space; E = (u,v)" title="\small E = (u,v)" /> 
, where 
<img src="https://latex.codecogs.com/svg.latex?\small&space; u,v \in V" title="\small u,v \in V" /> 
; 
<img src="https://latex.codecogs.com/svg.latex?\small&space; u" title="\small u" /> 
is defined as a parent and 
`<img src="https://latex.codecogs.com/svg.latex?\small&space; v" title="\small v" /> 
is a child node.

The final tree that is being generated contains all k-mers that were identified by the algorithm. The root of the tree is an empty node (meaning that it doesn’t have an associated nucleotide to it), while every other node has a maximum of four children (corresponding to the four nucleotides that can be found).

The current implementation of the algorithm works in a serial mode, starting with lower values of k and proceeding to higher values, given the user’s inputs. The maximum k value is an input parameter and a variable for further investigation. When the analysis for a particular k value is completed the analysis continues with the next k value.