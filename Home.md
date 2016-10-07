AltAnalyze is an extremely user-friendly and open-source analysis tool that can be used for a broad range of genomics analyses. These analyses include the direct processing of raw [RNASeq](RNASeq) or microarray data files, advanced methods for [single-cell population discovery](http://altanalyze.blogspot.com/2016/08/introducing-powerful-and-easy-to-use.html), differential expression analyses, analysis of alternative splicing/promoter/polyadenylation and advanced isoform function prediction analysis (protein, domain and microRNA targeting). Multiple advanced visualization tools and [à la carte analysis methods](Tutorials) are supported in AltAnalyze (e.g., network, pathway, splicing graph). AltAnalyze is compatible with various data inputs for [RNASeq](RNASeq) data ([FASTQ](http://altanalyze.blogspot.com/2016/08/using-ultrafast-sequence.html), [BAM](http://altanalyze.blogspot.com/2016/08/bye-bye-bed-files-welcome-bam.html), BED), microarray platforms ([Gene 1.0](AffyGeneArray), [Exon 1.0](AffyExonArray), [junction](JAY) and [3' arrays](CompatibleArrays)). This software requires no advanced knowledge of bioinformatics programs or scripting or advanced computer hardware. User friendly [videos](https://www.google.com/#q=altanalyze&tbm=vid), [online tutorials](Tutorials) and [blog posts](http://altanalyze.blogspot.com/) are also available.

[AltAnalyze documentation](http://www.altanalyze.org/help_main.htm) (UPDATE LINK!), stand-alone archives are provided at [sourceforge](https://sourceforge.net/projects/altanalyze/files/) as well as at [github](https://github.com/nsalomonis/altanalyze). For questions not addressed here, please [contact us](ContactUs).

**News Update** [8/31/16](News)

![http://www.altanalyze.org/image/AltAnalyze_structure_v4.jpg](http://www.altanalyze.org/image/AltAnalyze_structure_v4.jpg)

---

# Tips for Editing this Wiki

In order for the content/appearance of this wiki to be consistent and play nicely with the auto-generated help documentation located on Read The Docs (ADD LINK!), there are a few suggested guidelines to follow when editing wiki pages here:

## Links

Bare URLs (i.e. text copied and pasted from a browser URL bar) end up linking fine on GitHub wiki pages, but just show up as text when moved over to RTD. You need to make them links as follows:

    This is a bare URL: http://www.this-page-intentionally-left-blank.org/  
    ... but this will render properly at RTD: [http://www.this-page-intentionally-left-blank.org/](http://www.this-page-intentionally-left-blank.org/)  
    ... although better text is better: [Let's get meta!](http://www.this-page-intentionally-left-blank.org/)

This is a bare URL: http://www.this-page-intentionally-left-blank.org/  
... but this will render properly at RTD: [http://www.this-page-intentionally-left-blank.org/](http://www.this-page-intentionally-left-blank.org/)  
... although better text is better: [Let's get meta!](http://www.this-page-intentionally-left-blank.org/)

## Figures

A nice way to display figures is to use an `h3` header for the figure name (so it can be referenced), followed by a link to the image, a blank line, some text for the caption, then a horizontal rule. The reference name will be the figure name made lowercase with spaces replaced by hyphens and other characters removed (example below):

    ### Figure: Test
    ![](images/onlyATest.jpg)

    **This is a test:** Had this been an actual figure, it would have been informative. This is only a test.
    ***
    
    [Show me the figure!](Home#figure-test)

### Figure: Test
![](images/onlyATest.jpg)

**This is a test:** Had this been an actual figure, it would have been informative. This is only a test.
***
    
[Show me the figure!](Home#figure-test)

## Tables

Tables are formatted (and referenced) in much the same way as figures. Simply replace the image link with the table format below (created using pipes `|`). The table must be preceded by a blank line and there must be at least 3 hyphens in each column of the second row for the table to render properly. You can add whitespace to make the text easier to read (it doesn't matter for the final Markdown display, though):

    ### Table: Test

    | | Column 1 | Column 2 | Column 3 |
    | --- |:--- |:---:| ---:|
    | Justification | Left | Center | Right |
    | Numbers       | 25   | 6      | 2     |

    **Data:** Mmmmmmmm, data.
    ***

### Table: Test

| | Column 1 | Column 2 | Column 3 |
| --- |:--- |:---:| ---:|
| Justification | Left | Center | Right |
| Numbers       | 25   | 6      | 2     |

**Data:** Mmmmmmmm, data.
***

## References

A list of reference material for the wiki (papers, etc.) can be found in [References](References). Each citation is formatted as follows, with an anchor name that has the first authors last name and the year of publication:

    1. <a name="Doe2016"></a>Doe J, *et al.* (2016) [I can't Google myself!](https://en.wikipedia.org/wiki/John_Doe) *Journal* 1:2-3.

1. <a name="Doe2016"></a>Doe J, *et al.* (2016) [I can't Google myself!](https://en.wikipedia.org/wiki/John_Doe) *Journal* 1:2-3.

After adding a new citation there, a pretty link in the text can be made as follows:

    You think you have problems?<sup>[\[Doe2016\]](References#Doe2016)</sup>

You think you have problems?<sup>[\[Doe2016\]](Home#Doe2016)</sup>

## Extra HTML elements

Some extra HTML elements that I know of so far that work fine both on the GitHub wiki pages and on RTD:

- Anchors:

        [You never take me anywhere!](Home#Lets_go_here)
        
        <a name="Lets_go_here"></a>Here you go.

    [You never take me anywhere!](Home#Lets_go_here)
    
    <a name="Lets_go_here"></a>Here you go.

- Sub/Superscript:

        Been a while since I used L<sup>A</sup>T<sub>E</sub>X.

    Been a while since I used L<sup>A</sup>T<sub>E</sub>X.