# How it works

## General Idea
In order to investigate multiple values of the k parameter and identify a useful set of k-mers that are representative of the input data, our proposed algorithm is based on evaluation trees. Evaluation trees are generic, non-binary trees; in our case, each node corresponds to a single nucleotide and the full path from root to leaf corresponds to a single k-mer that has been located. 

At the beginning of the construction of an evaluation tree, a complete tree is being produced until a depth of four. The main idea of the algorithm is that, for every new k value that is being investigated, new depth nodes are added to the tree that correspond to the k-mers within the dataset, and the procedure is divided into two parts, training and pruning. During the training phase, every node, that corresponds to a k-mer that has been found, is added to the tree and an evaluation method is applied in order to get a metric of how representative each node (and consequently each k-mer) is for the whole data set. During the pruning phase, k-mers with small evaluation scores are being cut off the tree. Taking all these into account, we define a tree structure <img src="https://latex.codecogs.com/svg.latex?\small&space; T" title="\small T" /> as a pair `V,E` where `V` corresponds to a set of nodes and `E` corresponds to a set of edges. Consequently, `E` is subset of `V` meaning that `E = (u,v)`, where `u,v \in V`; `u` is defined as a parent and `v` is a child node.

<img src="https://latex.codecogs.com/svg.latex?\Large&space; u,v \in X" title="\small{ u,v \in X}" />


<img src="https://latex.codecogs.com/svg.latex?\Large&space; u,v \in X" title="\tiny u,v \in X" />

The final tree that is being generated contains all k-mers that were identified by the algorithm. The root of the tree is an empty node (meaning that it doesn’t have an associated nucleotide to it), while every other node has a maximum of four children (corresponding to the four nucleotides that can be found).

The current implementation of the algorithm works in a serial mode, starting with lower values of k and proceeding to higher values, given the user’s inputs. The maximum k value is an input parameter and a variable for further investigation. When the analysis for a particular k value is completed the analysis continues with the next k value.