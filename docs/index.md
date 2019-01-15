<img src="../images/logo.gif" width="400"/>

# What is AltAnalyze?

AltAnalyze is an extremely user-friendly and open-source analysis toolkit that can be used for a broad range of genomics analyses. These analyses include the direct processing of raw [RNASeq](RNASeq) or microarray data files, advanced methods for [single-cell population discovery](http://altanalyze.blogspot.com/2016/08/introducing-powerful-and-easy-to-use.html), differential expression analyses, analysis of alternative splicing/promoter/polyadenylation and advanced isoform function prediction analysis (protein, domain and microRNA targeting). Multiple advanced visualization tools and [à la carte analysis methods](Tutorials) are supported in AltAnalyze (e.g., network, pathway, splicing graph). AltAnalyze is compatible with various data inputs for [RNASeq](RNASeq) data ([FASTQ](http://altanalyze.blogspot.com/2016/08/using-ultrafast-sequence.html), [BAM](http://altanalyze.blogspot.com/2016/08/bye-bye-bed-files-welcome-bam.html), BED), microarray platforms ([Gene 1.0](AffyGeneArray), [Exon 1.0](AffyExonArray), [junction](JAY) and [3' arrays](CompatibleArrays)). This software requires no advanced knowledge of bioinformatics programs or scripting or advanced computer hardware. User friendly [videos](https://www.google.com/#q=altanalyze&tbm=vid), [online tutorials](Tutorials) and [blog posts](http://altanalyze.blogspot.com/) are also available.

<img src="images/AltAnalyzeOverview.gif" width="300"/>

***

[About Us](AboutUs)

[Contact Information](ContactUs)

[Downloads](https://sourceforge.net/projects/altanalyze/files/)

[1 Introduction](Introduction)

- [1.1 Program Description](Introduction#program-description)
- [1.2 Updates](Introduction#updates)
- [1.3 Implementation](Introduction#implementation)
- [1.4 Requirements](Introduction#requirements)
- [1.5 Installation](Introduction#installation)
- [1.6 Pre-Processing, External Files and Applications](Introduction#pre-processing-external-files-and-applications)
- [1.7 Help with AltAnalyze](Introduction#help-with-altanalyze)

[2 Running AltAnalyze](RunningAltAnalyze)

- [2.1 Where to Save Input Expression Files?](RunningAltAnalyze#where-to-save-input-expression-files)
- [2.2 Running AltAnalyze from the Graphical User Interface](RunningAltAnalyze#running-altanalyze-from-the-graphical-user-interface)
- [2.3 Running AltAnalyze from the Command-Line](RunningAltAnalyze#running-altanalyze-from-the-command-line)
- [2.4 AltAnalyze Analysis Options](RunningAltAnalyze#altanalyze-analysis-options)
- [2.5 Overview of Analysis Results](RunningAltAnalyze#overview-of-analysis-results)
- [2.6 Additional à la carte Analyses](RunningAltAnalyze#additional-à-la-carte-analyses)
- [2.7 AltAnalyze Results Viewer](RunningAltAnalyze#altanalyze-results-viewer)

[3 Algorithms](Algorithms)

- [3.1 Default Methods](Algorithms#default-methods)
- [3.2 Algorithm Descriptions](Algorithms#algorithm-descriptions)
- [3.3 Probe Set Filtering](Algorithms#probe-set-filtering)
- [3.4 Constitutive and Gene Expression Calculation](Algorithms#constitutive-and-gene-expression-calculation)
- [3.5 Alternative Splicing Prediction](Algorithms#alternative-splicing-prediction)
- [3.6 Protein/RNA Inference Analysis](Algorithms#proteinrna-inference-analysis)
- [3.7 Gene Annotation Assignment](Algorithms#gene-annotation-assignment)

[4 Using R with AltAnalyze](UsingR)

- [4.1 Interactivity with R](UsingR#interactivity-with-r)

[5 Software Infrastructure](SoftwareInfrastructure)

- [5.1 Overview](SoftwareInfrastructure#overview)
- [5.2 ExpressionBuilder Module](SoftwareInfrastructure#expressionbuilder-module)
- [5.3 AltAnalyze Module](SoftwareInfrastructure#altanalyze-module)

[6 Building AltAnalyze Annotation Files](BuildingAnnotationFiles)

- [6.1 Splicing Annotations and Protein Associations](BuildingAnnotationFiles#splicing-annotations-and-protein-associations)
- [6.2 Building Ensembl-Exon Associations](BuildingAnnotationFiles#building-ensembl-exon-associations)
- [6.3 Extracting UniProt Protein Domain Annotations Overview](BuildingAnnotationFiles#extracting-uniprot-protein-domain-annotations-overview)
- [6.4 Extracting Ensembl Protein Domain Annotations Overview](BuildingAnnotationFiles#extracting-ensembl-protein-domain-annotations-overview)
- [6.5 Extracting microRNA Binding Annotations Overview](BuildingAnnotationFiles#extracting-microrna-binding-annotations-overview)
- [6.6 Inferring Protein-Exon Associations Overview](BuildingAnnotationFiles#inferring-protein-exon-associations-overview)
- [6.7 Required Files for Manual Update](BuildingAnnotationFiles#required-files-for-manual-update)

[7 Evaluation of AltAnalyze Predictions](PredictionEvaluation)

[8 Analysis of AltAnalyze Results DomainGraph](ResultsAnalysis)

[References](References)

[FAQ](FAQ)