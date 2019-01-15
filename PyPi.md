# Installing and Running AltAnalyze via pip install

### Requirements
* python 2.7 (not compatible with python 3+)
* Tkinter (Ubuntu users may not have by default)
* setup tools install (pip command)
* 5GB free hard-disk space

### Installation
`pip install altanalyze`

Notes:
* **iGraph compatibility**: See [the igraph homepage](https://igraph.org/redirect.html) for help.
* **pysam support**: Pysam on Windows is not currently supported via the PyPi installer. Find the [binary windows](http://altanalyze.org) installer if you are processing BAM files.
* **Installation on Ubuntu**:
  1. Ensure all Ubuntu updates have been installed
  1. _Install Tkinter_: `apt-get install python-tk` _**(restart after)**_
  1. _Install setuptools_: `sudo apt-get install python-setuptools`

### Running AltAnalyze

**Graphical User Interface**: type `altanalyze` and return on the command-prompt

**Command-line Arguments**: type `altanalyze` followed by appropriate [command-line arguments](CommandLineMode). Example:
`altanalyze --update Official --species Sc --platform RNASeq --version EnsMart72`
