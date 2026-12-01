# CAP5150 final report: research artifacts

**Project:** Root Cause Analysis of Notable Real-World Breaches: A Comparative Study of Colonial Pipeline and Change Healthcare  
**Author:** Rialda Kotoric, University of Central Florida  
**Prepared:** November 30, 2026

## Status

The final report is complete. The supplied PDF has six body pages and one reference page. Its Code & Artifacts link immediately after the abstract points to this public repository:

https://github.com/LiteralFiguration/cap5150-final-report

## Readability revision

The November 30 readability revision expands compressed prose into connected sentences and reduces italic paragraph headings from 13 to 3. It retains the case findings, table contents, and current conclusion. The subsequent reference pass integrates two additional sources for eight cited works. The rebuilt PDF still has six body pages, with references beginning on page seven.

## Contents

| File | Purpose |
|---|---|
| `CAP5150_Final_Report.pdf` | Final compiled report with the public artifact link |
| `main.tex` | Complete report source using the supplied ACM sigconf template |
| `artifact-link.tex` | Public GitHub artifact URL used in the report |
| `references.bib` | Eight checked and cited bibliography entries |
| `images/pipeline.pdf` | Vector methodology pipeline figure |
| `evidence_matrix.md` | Readable source-backed comparison inherited from the milestone and updated with final-report pointers |
| `evidence_records.csv` | 30 labeled evidence and interpretation records with source locators |
| `incident_timelines.csv` | 12 dated or explicitly undated timeline entries |
| `source_register.csv` | Source roles, stable URLs, publication dates, locators, and evidence boundaries |
| `sources/INDEX.md` | Index of eight PDF reference copies, with original HTML/XML, figure assets, dates, and hashes |

## Method and source boundary

This is comparative documentary analysis, not attack reproduction. Five sources provide the incident record: the Colonial House hearing, Witty's prepared Change Healthcare testimony, the House Energy and Commerce summary, CRS Insight IN12330 (April 24, 2024 version), and CISA's Colonial retrospective. NIST SP 800-61r3 supplies the framework. Neprash et al. (2022) add broader healthcare research, and the joint #StopRansomware Guide (October 2023) supports defensive recommendations. NIST supplies a retrospective analytical framework rather than incident observations. The Change summary and Witty testimony refer to the same hearing and are not independent corroboration.

Evidence labels are D (directly reported witness statement), R (reported synthesis), I (study interpretation), and U (unresolved). Mixed labels retain a reported condition alongside an unresolved explanation. Control status is specific to a system or access path; unreported is not absent.

The incident record is historical: Colonial testimony is from June 2021, with public-impact context from CISA's 2023 retrospective; Change observations are from April-May 2024. The report makes no claim about final recovery, notification, or legal status as of 2026.

## Review the evidence and timeline calculations

The evidence records identify each statement's source and locator. The source register explains the role and boundaries of each document. The timeline entries retain event names and the precision of the dates reported in those sources.

Calendar subtraction gives eight days from Colonial's earliest identified access on April 29 to ransom-note discovery on May 7. It gives nine days from Change's reported access on February 12 to ransomware deployment on February 21. The report retains these named endpoints beside the intervals. Their endpoints differ, so these are not equivalent detection metrics or recovery rankings. Readers can check the dates against `incident_timelines.csv` and the cited source passages.

## Compile the report

Keep `main.tex`, `artifact-link.tex`, `references.bib`, and `images/pipeline.pdf` in this directory structure. The supplied PDF was compiled with Tectonic 0.17.0 and its ACM class v1.83 (2022/02/19). A local command is:

```sh
tectonic main.tex
```

For editing in Overleaf, import the source files and choose `main.tex` as the main document. XeLaTeX is the closest compiler to the build used here. A different TeX or ACM package version can change page breaks, so check the six-body-page requirement after recompiling.

The repository address is already defined in `artifact-link.tex`:

```latex
\newcommand{\ArtifactLink}{\url{https://github.com/LiteralFiguration/cap5150-final-report}}
```

After recompiling, check that the link appears immediately below the abstract. The repository provides the report, source files, evidence records, timelines, and reference archive. The archive preserves source authorship and distinguishes original PDFs from reformatted reading copies.

## Template and reference notes

The supplied title/author placeholders and example headings were replaced with the report content. ACM sigconf fonts, margins, columns, and baseline spacing were retained. `tabularx` formats the tables and `placeins` keeps the comparison table before Discussion. The template's existing `pagestyle{plain}` is repeated after `maketitle` to remove the sample conference header. `raggedbottom` prevents large blank gaps from being stretched between paragraphs; a 1em emergency line-breaking allowance eliminates overfull lines. Neither changes font size, margins, or baseline spacing. The source adds an accessibility description to the pipeline figure.

The reference pass corrected the Colonial OT locator to printed p. 40, distinguished printed pages from PDF viewer pages, added explicit locators throughout, retained the fixed April 24, 2024 CRS PDF version, and updated web retrieval dates. CISA's original page and NIST's original PDF were retrieved directly during the final reference pass. The archive distinguishes original PDFs from reformatted reading copies and preserves original webpage HTML and research-article XML.

The analysis cannot establish full network architecture, every organizational cause, independent containment effectiveness, or the effects of hypothetical alternative defenses. These limits are retained in the report.
