---
uid: FlexCelReport.DebugIntelligentPageBreaks
description: FlexCelReport.DebugIntelligentPageBreaks
---

# FlexCelReport\.DebugIntelligentPageBreaks Property

Set this value to true if you want to analyze how FlexCel is setting up the intelligent page breaks\. When this property is true, FlexCel will add one row at the top of the spreadsheet \(if the sheet has keeptogether column ranges\),  and one column at the left of the spreadsheet \(if the sheet has keeptogether row ranges\)\.
This row and column will show the levels of keeptogether in the respective column and row\. See ['Debugging intelligent page breaks' in the Reports Designer Guide](xref:ReportsDesignerGuide#debugging-intelligent-page-breaks) for more information\.


## Remarks

You can also set this property in the template, by writing \<\#Debug Intelligent Page Breaks> in the expressions column in the config sheet\.


## Syntax

**Namespace:** [FlexCel.Report](../index.md)

<pre><code class="lang-cs hljs">public Boolean DebugIntelligentPageBreaks { get; set; }</code></pre>

## See also

* [FlexCelReport](../FlexCelReport/index.md)

