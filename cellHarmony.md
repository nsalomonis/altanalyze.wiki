## Supervised Cell-State Classification analysis with cellHarmony ##

### Introduction ###

CellHarmony is a cell-matching algorithm to identify a cell's most similar analogue in a distinct single-cell RNA-Seq (scRNA-Seq) dataset. CellHarmony compares the expression profile of a given cell/sample in a query dataset to that in a reference [ICGS](ICGS) or [MarkerFinder](MarkerFinder) dataset, based on the relative euclidean distance of a query cell profile to all reference cells. CellHarmony uses [ICGS](ICGS) or [MarkerFinder](MarkerFinder) derived genes and cells as a reference for deriving lineage predictions in a new query single-cell dataset, allowing for comparisons between distinct datasets and even single-cell technologies. While CellHarmony matches each individual cell in a query dataset to a single cell in the reference, a single reference cell can be associated with many cells in the query. Although designed for scRNA-Seq, the method can be used for any dataset in which [ICGS](ICGS) or [MarkerFinder](MarkerFinder) was run in AltAnalyze. 

ICGS Performs the following steps:
  1. Converts ICGS result text file (Guide3 result or MarkerFinder) from median folds to raw log2 expression files (reference).
  2. Converts input queried gene expression file (unfiltered) to log2 expression (query)
  3. Converts and links gene IDs in the reference and query to a common ID type automatically.
  4. Performs a k-nearest neighbor multiclass analysis comparing each cell in the query against each cell in the reference, for matching ICGS reference genes.
  5. Each classified cell is inserted into the query heatmap and as a separate reference-classified ordered heatmap.
  6. Differentially expressed genes are obtained for common classified ICGS cell-states, comparing query to reference cell expression values for all genes and for each cell state.

CellHarmony produces multiple outputs from its analysis:
  1. Heatmap of classified cells against the reference in ICGS order (cells and genes)
  2. Heatmap of all reference and query cells in ICGS order
  3. Similarity scores derived from the [LineageProfilerIterate](https://github.com/nsalomonis/altanalyze/wiki/SampleClassification) module of AltAnalyze.
  4. Differentially expressed genes directly comparing query and reference cells for each cell population (in progress).

All Results are saved to the query dataset folder (see DataPlots for heatmaps).

## Running ICGS Through the AltAnalyze Graphical Interface ##

First, download the latest version of AltAnalyze from Github or http://www.altanalyze.org. Install the appropriate species gene database when prompted. If starting with FASTQ or BAM files, see the main AltAnalyze documentation [here](http://altanalyze.readthedocs.io/en/latest/RunningAltAnalyze/#running-altanalyze-from-the-graphical-user-interface). 
  1. Open AltAnalyze and proceed to the main menu. Select your species and platform for analysis.
  2. Perform ICGS analysis on your query dataset as described [here](http://altanalyze.readthedocs.io/en/latest/RunningAltAnalyze/#running-altanalyze-from-the-graphical-user-interface). Find the final ICGS results in the "ICGS" folder within the project output directory. 
  3. Re-open AltAnalyze and select the same species/dataset options.
  4. Proceed to the "Additional Analyses" menu, then select the option "Cell State Classification" and proceed.
  5. Under "Select the tab-delimited expression file for cell classification", select an expression file (log2 or non-log raw expression) for the query dataset to be classified. Non-log expression values will be automatically converted to log2.
  6. Under "(optional) Select an ICGS or MarkerFinder reference file for cellHarmony", select one of the ICGS text file outputs in the ICGS results directory for the reference dataset. We recommend Guide3 results. Although these results are comprised of relative gene expression differences, the software will find the source expression file (ExpressionInput directory) for the reference ICGS data and output a new reference with the log2 expression values. 
  7. Select Continue to run. Depending on the size of the query and reference, the analysis will takes minutes (hundreds of cells) to hours (tens of thousands of cells). When complete, the program will display a heatmap of results for the query only. After the user closes this, the results for the reference and query combined will appear. All result files will be saved to the query file output directory (heatmap images, heatmap text files, classification results).
  8. To re-visualize these results, perform embedded pathway analysis, the user can go back to the "Additional Analyses" menu, select the "Hierarchical Clustering" option, and select the text file in the query directory with the suffix "-ReOrdered.txt" or "-ReOrdered-Query.txt" for the query only data, with the "Cluster rows" and "Cluster columns" options both set to "no" (use the original clustering). We recommend the user try different color schemes, Heatmap color contrast options, GeneSet cluster enrichment options as more clearly described [here](https://github.com/nsalomonis/altanalyze/wiki/Heatmaps). 

## Running cellHarmony Through the command-line ##
An introduction to running AltAnalyze on the commandline can be found [here](https://github.com/nsalomonis/altanalyze/wiki/CommandLineMode). Prior to running AltAnalyze make sure you install the latest species database (e.g., python AltAnalyze.py --update Official --species Mm --platform RNASeq --version 72). Examples of running ICGS using different single-cell platforms and options can be found in the above introductory link. Once ICGS is run, you can simply run cellHarmony with the below command:

```javascript
python AltAnalyze.py --cellHarmony yes --platform "RNASeq" --species Mm 
  --input "/ExpressionInput/exp.isogenic-mutation.txt"
  --reference "/ICGS/Clustering-exp.control-Guide3 Fos-hierarchical_cosine_correlation.txt" --correlationCutoff 0.6 --referenceType centroid
```

See the above graphical user interface description for results file and visualization. To re-generate the heatmaps, the user can run these commands through the command-line as such:

```javascript
python AltAnalyze.py --image hierarchical --platform "RNASeq" --species Mm 
  --row_method None --column_method None --color_gradient yellow_black_blue
  --GeneSetSelection BioMarkers --display False --contrast 5 --normalization median
  --input "/ExpressionInput/Guide3_exp.isogenic-mutation-ReOrdered.txt"
```