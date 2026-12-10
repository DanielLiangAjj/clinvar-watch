# ClinVar Watch

A saved copy of the ClinVar Watch dashboard: <https://danielliangajj.github.io/clinvar-watch/>

ClinVar is the public archive where clinical labs record what they think a genetic variant
means: disease-causing, harmless, or uncertain. ClinVar Watch follows every label in every
monthly copy of the archive since 2012 and ranks the variants whose label is most likely to
cross the care-changing line within 12 months: the line between "disease-causing or likely
so" and everything else.

This repository holds the page and its data, not the pipeline that made them. The data come
from the ClinVar copy that NCBI stamped 2026-11-29.

The project's own dashboard looks up any variant in ClinVar through a small server. This
host has no server, so the copy holds saved look-ups instead: the gene box answers for the
456 genes named on the page, and 18,671 variants can be opened. The page says so in its
first lines.

Addresses:

- `?v=<Variation ID>` opens one variant, for example
  <https://danielliangajj.github.io/clinvar-watch/?v=185084>
- `?gene=<symbol>` fills the watch list's gene box, and `?only=<section>` shows one
  section alone, for example
  <https://danielliangajj.github.io/clinvar-watch/?only=watch&gene=BRCA2>

Data: NCBI ClinVar full XML releases, public domain. Built by Yilun (Daniel) Liang for
EECS E6893 Big Data Analytics, Columbia University, fall 2026. A research tool, not medical
advice.
