# Installation

Prior to executing kmerAnalyzer, you need to download and install [Python](https://www.python.org/). The framework was initially implemented in **Python 2.7** version, but it seems to work pretty well in **Python 3.8** too.

## Dependencies
- [numpy](https://numpy.org/install/) 
- [pandas](https://pandas.pydata.org/getting_started.html)

You can either install the required packages via [pip](https://pypi.org/project/pip/):

```
pip install numpy
pip install pandas
```

or using [conda](https://docs.conda.io/en/latest/):

```
conda install numpy
conda install pandas
```

## Download and execute project
1. At first, you need to change your local directory into the desired folder and download kmerAnalyzer repository. Open a terminal and type the following commands.

```
cd path/to/localDirectory
git clone https://github.com/BiodataAnalysisGroup/kmerAnalyzer.git
```

2. After the downloading procedure is finished, change again your local directory to `/kmerAnalyzer` local repository.

```
cd kmerAnalyzer
```

3. In order to reproduce the results stored into our github repo, just execute the `featuresExtraction.py` script.

```
python featureExtraction.py
```

For more information concerning the execution, please visit our [Examples](https://github.com/BiodataAnalysisGroup/kmerAnalyzer/wiki/Examples) page.