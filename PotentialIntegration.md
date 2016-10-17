# Useful Extensions to Consider #

### Visualization ###

  * [RNA-Seq analysis](http://rnaseqlib.readthedocs.io/en/clip/)
  * [Network visualization](https://github.com/pmatiello/python-graph)
  * [Python graph-tool](https://graph-tool.skewed.de/)
  * [RNA-Seq isoform visualization](http://splicegrapher.sourceforge.net/) (requires Matplotlib and PyML)
  * [2D and 3D Graphics in Python](http://vermeulen.ca/python-graphics.html)
  * [Advanced table viewer](http://www.nemethi.de/tablelist/tablelist.html)
  * [Interactive heatmap, network and other in Orange](http://www.biolab.si/supp/bi-visprog/dicty/Heat%20Map.htm)
  * [Methylation-sequencing visualization](https://github.com/simonvh/fluff)
  * [Interactive visualization](http://bokeh.pydata.org/en/latest/)
  * [Biclustering](http://scikit-learn.org/stable/auto_examples/bicluster/plot_spectral_biclustering.html)
  * [Sircah](http://www.bork.embl.de/Sircah/index.html)
  * [Sub-pathway based python GSEA DiffPath](https://github.com/aditi9783/DiffPath)

### Data Analysis ###

  * [HTSeq](http://www-huber.embl.de/users/anders/HTSeq/doc/overview.html)
  * [Exon expression extraction](https://github.com/arq5x/bedtools2)
  * [PCA and clustering](http://emergent.brynmawr.edu/eprg/?page=PyroModuleAnalysis)
  * [RNA-Seq QC and visualization](http://rseqc.sourceforge.net/)
  * [RNA-Seq QC and visualization](http://archive.broadinstitute.org/cancer/cga/rna-seqc)
  * Evaluate [ICA](http://en.m.wikipedia.org/wiki/Independent_component_analysis#section_2) for LineageProfiler
  * [Genomic evaluation of qPCR primers](http://quwubin.cn/MFEprimer/)
  * [Databases for probe-level splicing analyses](http://affymetrix2.bioinf.fbb.msu.ru/files.html)
  * [GEO data import](http://bcbio.wordpress.com/2010/01/02/automated-retrieval-of-expression-data-with-python-and-r/)
  * [Sweave for python](http://stackoverflow.com/questions/2161152/sweave-for-python)
  * [SplicingCompass in R](http://www.ichip.de/software/SplicingCompass.html) (BAD LINK!)
  * [Pycogent for probabilist genomics](http://pycogent.org)

note: Win32 and Win64 unofficial installers can be found [here](http://www.lfd.uci.edu/~gohlke/pythonlibs/)

# Visualization Software Installation Notes #

### python-graph (build Cytoscape like networks) ###

1. `easy_install python-graph-core`
2. `easy_install python-graph-dot` (possible dependency)
3. install graphviz (dependency for dot and graphviz)
    * install MacPorts (easy install for mac apps - from dmg)
    * sudo install graphviz
4. Ran example python-graph file and received a warning about trying to import the module gv. The module gv appears to be local to python graph and is called when graphviz is found in the indicated path (path is manually specified in the test code). No graphviz folder containing a folder named python found. No solution on the Wiki for mac.
5. Tried to install pygraphviz (not sure if this is related) using `easy_install`, does not appear to be related.
6. Stopped here... failed.

### pyGraphViz ###

Saw on [Stack Overflow](http://stackoverflow.com/questions/5639049/setting-graph-attributes-in-pygraph) that pyGraphViz can run virtually the same example and work without using the above python-graph... this worked! Use this instead (only dependency is graphviz and possibly dot - not sure). Need to test on PC and Linux.

### MatPlotLib (make charts) ###

1. Depends on numpy (already installed)
2. `easy_install matplotlib`... encountered several errors, but installed. As an alternative can install from [here](http://matplotlib.sourceforge.net) (installs numpy).
3. Tried [this](http://www.thetechrepo.com/main-articles/465-how-to-create-a-graph-in-python) - worked great!
4. Tried the animation examples on the website and encountered a common error:
    * File "/Library/Frameworks/Python.framework/Versions/2.7/lib/python2.7/site-packages/matplotlib-1.1.0-py2.7-macosx-10.6-intel.egg/matplotlib/animation.py", line 248, in <i>blit_clear </i> a.figure.canvas.restore_region(bg_cache<a href='a.md'>a</a>)
    * AttributeError: 'FigureCanvasMac' object has no attribute 'restore_region'
    * No function restore_region in the class FigureCanvasMac in the module “backend_macosx.py” (only one that contains FigureCanvasMac).
    * After contacting the MatPlotLib community, discovered that setting blit=False will fix this problem.

### iGraph (directed networks with arrows) ###

1. Depends on Cairo for non-SVG based visualization (PNG, PDF).
2. amd64bit installer from: <a href='http://www.lfd.uci.edu/~gohlke/pythonlibs/'>http://www.lfd.uci.edu/~gohlke/pythonlibs/</a>
3. cairo dependencies from <a href='http://ftp.gnome.org/pub/gnome/binaries/win64/dependencies/'>http://ftp.gnome.org/pub/gnome/binaries/win64/dependencies/</a> as described here: <a href='http://www.cs.rhul.ac.uk/home/tamas/development/igraph/tutorial/install.html#installing-igraph'>http://www.cs.rhul.ac.uk/home/tamas/development/igraph/tutorial/install.html#installing-igraph</a>