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
<img src="https://latex.codecogs.com/svg.latex?\small&space; E=(u,v)" title="\small E=(u,v)" /> 
, where 
<img src="https://latex.codecogs.com/svg.latex?\small&space; u,v \in V" title="\small u,v \in V" /> 
; 
<img src="https://latex.codecogs.com/svg.latex?\small&space; u" title="\small u" /> 
is defined as a parent and 
`<img src="https://latex.codecogs.com/svg.latex?\small&space; v" title="\small v" /> 
is a child node.

The final tree that is being generated contains all k-mers that were identified by the algorithm. The root of the tree is an empty node (meaning that it doesn’t have an associated nucleotide to it), while every other node has a maximum of four children (corresponding to the four nucleotides that can be found).

The current implementation of the algorithm works in a serial mode, starting with lower values of k and proceeding to higher values, given the user’s inputs. The maximum k value is an input parameter and a variable for further investigation. When the analysis for a particular k value is completed the analysis continues with the next k value.

### Training phase
During the training phase of a particular k value, a new level of depth k is added to the tree. The main goal is to identify all k-mers that are found within the dataset for the given depth. Once a k-mer is found, the tree is parsed to identify if the particular k-mer already exists in the tree. If it does, the k-mer count value is updated and the process continues. If not, a new node is added to the corresponding path.
The k-mer reading begins from the root of the tree and follows the unique path that corresponds to each specific k-mer. For example, when reading k-mer ACGT, the tree traversal begins from the root to the first level node A, then to the second level node C and so on. It is important to notice that the construction of a new level of depth k is being done based on the already existing structure, formed by lower k-values. For instance, when reading the k-mer ACACACGT, the main goal of the procedure is to traverse the tree from the root to node G at depth seven and create a new T node, in case it doesn’t exist. However, this scenario is not feasible if the current path has been pruned at an earlier stage at depth five. In this case, the procedure moves on to the next k-mer.

For every node that is added to the tree, an evaluation score is assigned to the specific node indicating the significance of the underlying k-mer. When the new tree is generated, the process continues with the pruning phase.

### Pruning phase
The pruning phase takes place at the end of the training process, when all sequences have been examined, During this process, k-mers - of fixed length, specified by the k-value that is being examined - are being re-evaluated, based on their total counts and length. If the evaluation score of a child node 
<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; v" title="\normalsize v" /> 
is less than the score of the parent 
<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; u" title="\normalsize u" /> 
then the particular child is cut off the tree. Once a node is removed, it cannot be reconstructed, and the related k-mer stops being investigated in the data set.

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; if evaluation_{v} < evaluation_{u} \Rightarrow v \text{ is removed from } T"/> 
</p>

### Evaluation
An important part of the proposed algorithm is evaluation.  Every new leaf that is added to the tree is assigned with an evaluation score which represents how useful the k-mer, which is constructed from the related path, is to the whole data set. 

The score for a particular node `n` with a depth `k`, is calculated as:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; evaluation_{n} = \frac{p_{kmer}}{p_{uni}}"/> 
</p>

where <img src="https://latex.codecogs.com/svg.latex?\normalsize&space; p_{kmer}"/> represents the probability of finding the specific k-mer, constructed by the path root to node in the dataset, and <img src="https://latex.codecogs.com/svg.latex?\normalsize&space; p_{uni}"/> is the probability of finding the specific k-mer assuming that all the other k-mers follow the uniform distribution. Given the latter, we have that for the fixed depth `k`:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; p_{uni} = {({\frac{1}{4})}^{k}"/> 
</p>

<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; p_{kmer}"/> is calculated by counting the number of occurrences of a k-mer `count`  and the whole number of the processed data `examined`. Taking all into account, the evaluation is calculated as follows:

<p align="center">
<img src="https://latex.codecogs.com/svg.latex?\normalsize&space; evaluation_{n} = {4}^{k} \cdot \frac{counts}{examined}"/> 
</p>

