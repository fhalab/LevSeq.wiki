Note LevSeq runs best (at least for the demultiplexing) using Ubuntu. We would strongly recommend thus using the demultiplexing on the sequencing computer and then doing all the analyses on any other computer.

```
conda create --name levseq python=3.10 -y
```

```
conda activate levseq
```

From the LevSeq folder, install the package using pip:

```
pip install levseq
```
#### Dependencies 

1. Samtools: https://www.htslib.org/download/ 
```
conda install -c bioconda -c conda-forge samtools
```
or for mac users you can use: `brew install samtools`

2. Minimap2: https://github.com/lh3/minimap2
```
conda install -c bioconda -c conda-forge minimap2
```
or for mac users you can use: `brew install minimap2`
Once dependencies are all installed, you can run LevSeq using command line.
3. GCC version 13 and 14 are both needed
For Mac M chip users: installation via homebrew
```
brew install gcc@14
brew install gcc@13
```
For Linux users: installation via conda 
```
conda install conda-forge::gcc=14
conda install conda-forge::gcc=13
```
