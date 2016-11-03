# Editing TBD

Wherein I list the outstanding documentation issues I haven't completed yet...

## Read The Docs related:

- Add favicon?
- Adjust theme to allow more depth in the table of contents sidebar.

## Help documentation:

- [This section](RunningAltAnalyze/#altanalyze-viewer) originally made a reference to Section 2.2, but it's in Section 2.2 already. Where should it refer to? (just say see above)
- [This section](RunningAltAnalyze#analysis-specific-required-variables) has a broken link, so I'm unsure what wiki page it should be redirected to. (remove)
- [This section](RunningAltAnalyze#cel-file-summarization) has a bad link for the MADS application. I couldn't find an alternative site to link to. (link to paper?)
- [This section](RunningAltAnalyze#gene-expression-summary-data) says "...(see “Select expression analysis parameters”, in Section 2.3...", but section 2.3 deals with running from the command line. Should this link to [Figure 2.6](RunningAltAnalyze#figure-26) instead? (link to bullet point)
- [This section](RunningAltAnalyze#alternative-exon-summary-data) says "Four sets of results files are produced in the end:", but then has **8** bullet points following it? Also, the link in bullet 10 doesn't resolve properly on RTD, probably since HTML has to be used instead of Markdown to render the list with a different starting number. (should be eight)
- The end of the paragraph [here](RunningAltAnalyze#additional-à-la-carte-analyses) has a link to section 2.4, but 2.3 is the section that deals with command-line options. (link to 2.3)
- [This section](RunningAltAnalyze#principal-component-analysis-pca) has a link to section 2.5, but it's unclear if this is the right section to link to. (remove)
- [This section](RunningAltAnalyze#venn-identifier-comparison-analyses) has a link to an open-source code called "venn.py", but that link is no longer valid. (repository no longer maintained)
- [This section](Algorithms#linear-regression) mentions a paper in preparation, which I assume has been completed and submitted. What should it be? (nuke paragraph)
- In [this section](Algorithms#exhaustive-protein-domainmotif-analysis), should the link to figure 3.2 actually be a link to figure 3.4? (yes, 3.4)
- There's a typo in [Figure 5.1](SoftwareInfrastructure#figure-51): "AltAnalzye...". (crop image)
- In [this section](BuildingAnnotationFiles#exon-and-gene-arrays), bullet 2 lists "Text S1 Figure 1", but it's unclear which figure that should link to (perhaps figure 3.1 that's linked in bullet 4, but it's not certain that that one is correct either). Also, is there a link to use for SubgeneViewer in bullet 3? (link to 3.3 for both, change Cytoscape to AltAnalyze, link to figure 2.12)
- [This section](BuildingAnnotationFiles#extracting-ensembl-protein-domain-annotations-overview) has a bad link to an Ensembl gene. (new link)
- [This section](BuildingAnnotationFiles#extracting-microrna-binding-annotations-overview) has a bad link in the third bullet point. (fix new link)
- In the first paragraph [here](PredictionEvaluation), is Sugnet (2006) or Boutz (2007) supposed to be cited for the supplemental tables (Boutz was in the original help document, but Sugnet is the one with 4 tables)? (use Boutz)
- [This section](PredictionEvaluation#conclusions) says "see Materials and Methods for description", but doesn't have a source cited. (remove)

## Individual wiki pages:

- [AboutUs](AboutUs): Bios and links need to be updated. (done)
- [AltAnalyze](AltAnalyze): The CodeLink link just defaults to Applied Microarrays homepage. Another link like this is in [CompatibleArrays](CompatibleArrays). (removed)
- [AnalyzingASResults](AnalyzingASResults): There's a reference to section 2.3 (command-line options) of the documentation that should probably be to 2.5 (where a discussion of output files takes place). (yes)
- [AnalyzingGEResults](AnalyzingGEResults): There's a reference to section 2.3 (command-line options) of the documentation that should probably be to 2.5 (where a discussion of output files takes place). (yes)
- [ArrayNormalization](ArrayNormalization): Indenting code to be under the bullets is buggy on RTD. Just have to leave it un-indented for now.
- [BEDTools](BEDTools): Bad link for directions to install on Windows. (removed)
- [CommandLineMode](CommandLineMode): The last 4 links go to wiki pages that don't exist. (Have to be written)
- [CommandLinesWorkflows](CommandLinesWorkflows): This is an (almost) verbatim copy of section 2.3 of the help docs. Should it be deleted altogether (and maybe merge small differences into the existing section)? (merge and add link)
- [ContactUs](ContactUs): Needs updating, and the issue tracking link is broken. (link to Github)
- [CrossHybProbesets](CrossHybProbesets): Link for MADS software is broken. (link to paper)
- [GeneExpCalculation](GeneExpCalculation): Link for MADS software is broken. Also, last section appears unfinished. (link to paper)
- [GOElite](GOElite): 2 broken links. (fixed)
- [Heatmaps](Heatmaps): First link is broken. (fixed)
- [News](News): There are bad links for 9/10/10 and 6/5/10. I guess we can just ignore them since they're so old? (leave)
- [PathwayVisualizaton](PathwayVisualizaton): Broken link. (fixed)
- [PotentialIntegration](PotentialIntegration): The links for "PCA and clustering" and "SplicingCompass in R" might not be right. (don't worry)
- [References](References): Citation 10 is never used in the original help docs. Also, sort alphabetically? (remove)
- [StandAloneDependencies](StandAloneDependencies): Bad link for PyInstaller patch. (leave?)
- [Tutorial_AltExpression_RNASeq](Tutorial_AltExpression_RNASeq): There's a reference to section 2.3 (command-line options) of the documentation that should probably be to 2.5 (where a discussion of output files takes place). (yes)
- [Tutorial_AltExpressionAnalysis](Tutorial_AltExpressionAnalysis): There's a reference to section 2.3 (command-line options) of the documentation that should probably be to 2.5 (where a discussion of output files takes place). (yes)
- [Tutorial_GeneExpressionAnalysis](Tutorial_GeneExpressionAnalysis): Broken link to sample data file "ExpressionOutput.zip". (remove)
- [UpdateHistory](UpdateHistory): Just leave old broken links alone? (yes)
- [VennAnalysis](VennAnalysis): There's a link to an open-source code called "venn.py", but that link is no longer valid. (see above)