# Examples

This is a mini tutorial on how to execute properly kmerAnalyzer. It consists of three subtopics: Inptu, Output and Parameters.

## Input
The input is placed inside `data` directory and it should be a **single** fasta file. As an example, we have uploaded `sra_data.fasta` file. Feel free to delete this file and use yours instead.

<p align="center">
  <img width="1168" height="629" src="pictures/input_figure.png">
</p>

## Output
The total output of the project lies inside `Output folder`. 

<p align="center">
  <img width="1156" height="556" src="pictures/output_figure.png">
</p>

As you can see, inside the folder there are two CSV files and one subfolder.

1. `clust_data.csv`: This file is actually the data matrix that we aimed for. Every sequemce is being represented by a number k-mer based features. The value of every feature is the number of times each k-mer was detected in the current sequence.

<p align="center">
  <img width="1158" height="679" src="pictures/clust_data_matrix.png">
</p>

2. `heades_to_IDS.csv`: This file maps the headers of each sequence from fasta input to code names ID-1, ID-2 etc..

<p align="center">
  <img width="327" height="516" src="pictures/headers_to_ID.png">
</p>

3. The name of the subfolder is the name of the input file, without of course the `.fasta` suffix. If we open this folder:

<p align="center">
  <img width="768" height="525" src="pictures/output_figure_2.png">
</p>

We can see that there are three CSV files inside:

1. `output.csv`: Contains the list that is generated from the kmer-tree. Every row represents a k-mer. The first column is the k-mer itself, the second is the length of the k-mer, the third column its frequency (the number of times that was detected in the input data) and the fourth one is its evaluation in the tree. 

<p align="center">
  <img width="405" height="410" src="pictures/kmer_matrix.png">
</p>

2. `seqIndices.csv` and `timesPerSeq.csv`: The two remaining files are associated with the sequences that every k-mer appears, and the number of times that each k-mer appears in every sequence occurs as well. This information, however, is summarized into `clust_data.csv` matrix.

## Parameters

This version of kmerAnalyzer contains two important parameters: `kmax` and `eval_factor`.
