# Editing TBD

Wherein I list the outstanding documentation issues I haven't completed yet...

## Read The Docs related:

- Add favicon?
- Adjust theme to allow more depth in the table of contents sidebar.

## Help documentation:

- [In this section,](RunningAltAnalyze#alternative-exon-summary-data) the link in bullet 10 doesn't resolve properly on RTD, probably since HTML has to be used instead of Markdown to render the list with a different starting number.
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