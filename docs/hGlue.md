## Introduction ##

The [human hGlue array](http://gluegrant1.stanford.edu/~DIC/GGHarray/) is a next generation Affymetrix exon and exon-exon junction microarray that probes several hundred thousand transcript features and over 20 thousand genes. Support for this arrays is introduced in AltAnalyze version 2.0.6. Gene database versions prior to EnsMart62 and executable versions of AltAnalyze prior to version 2.0.6 are not compatible with JAY array analyses.

Both exon and exon-junction analyses are executed in series on these arrays, produce separate result files for exon based alternative exon analyses (FIRMA, splicing-index, MiDAS) for single probesets and reciprocal exon-junction paired analyses (Linear Regression, ASPIRE). This allows the user to assess a change in exon inclusion based on combined junction and exon evidence. Methods used for reciprocal exon-junction analyses are the same as those used for the older generation [AltMouse](AltMouse) junction array<sup>[\[Salomonis2010\]](References#Salomonis2010)</sup> and the [JAY](JAY) array.

## Details ##

Publications describing AltAnalyze used with the hGlue arrays are anticipated in the near future, however, analyses with these arrays are also possible with other published methods<sup>[\[Xu2011\]](References#Xu2011)</sup>.