# Series outline

One idea, nine angles: banking formats are layers of one stack, not competing standards. Every article links
<https://github.com/wallaceespindola/demystify-banking-formats>, uses the story and facts in
[../spec/PRD-banking-formats-map.md](../spec/PRD-banking-formats-map.md), and copies snippets verbatim from
`docs/samples/` and `examples/`. Titles and angles differ; no paragraph is shared between platforms.

| Platform | Working title | Angle | Snippets | Diagrams |
| --- | --- | --- | --- | --- |
| Dev.to | pain, pacs, camt, MT, MX: a field guide to banking formats | Hands-on reading guide: open each sample file, what to look at, how to tell them apart, run the examples | pain.001 levels, CODA record lines, MT940 `:86:`, camt.053 entry, `make run` output | format-layers (shared), own "which format am I looking at" decision flow |
| DZone | A canonical model for bank statement migration: CODA and MT940 to camt.053 | Enterprise pattern: anti-corruption layer, one canonical `Statement`, parallel run and reconciliation gates, ownership of format adapters | `Statement` record, the three parser classes as adapters, test that checks each against one expected statement | own migration architecture (PlantUML), own parallel-run flow |
| Medium | Why are there so many banking formats? | Opinion essay: the acronyms are layers, history explains the mess, what I think developers should stop doing | at most one short sample (the MT103 truncation) | format-layers (shared), own timeline (MT era to ISO 20022) |
| LinkedIn | Bank formats compared: a solution architect's view | Technical comparison of formats as integration contracts: data capacity, identifiers, validation gates, versioning, security, PSD2 as another integration style, the choices an architect makes; no tables | one extract each of CODA, MT940, camt.053, pain.001, pacs.008, MT103 and a PSD2 response, loss-report lines, XXE setting, `make run` line | own formats-by-job diagram |
| Substack | Keep one statement model, whatever the bank sends | Code & Coffee habit note: one canonical model, adapters per format; coffee-length | `Statement` record, `make run` line | own small adapter sketch |
| InfoQ | From Fixed-Width Files to ISO 20022: How Banking Message Standards Converged | Trend and pattern analysis for architects: history with dated sources, the layered model, the translation-loss risk, where it goes (structured addresses, PSD3/PSR, APIs) | one short pacs.008 vs MT103 comparison | own original: convergence timeline, own original layer model |
| JavaPro | Three statement formats, one Java model: parsing CODA, MT940 and camt.053 in Java 25 | Code walkthrough: records, switch with patterns, positions vs tags vs XML, XXE, tests; then pacs.008 to MT103 loss report | full listings from `examples/` | own original class diagram, own original parse-flow diagram |
| Hashnode | What three bank statement parsers taught me about CODA, MT940 and camt.053 | Build log, first person: the dead ends in the first version (CODA 21/23 pairing, multi-line `:86:`, value versus entry date, nested camt.053 amounts) and the tests that pin each fix; original on Hashnode, no canonical | `CodaParser`, `Mt940Parser`, `Camt053Parser` excerpts, the regression tests, `EXPECTED` | own CODA record-handling flowchart |
| HackerNoon | The bank file everyone calls legacy is the most honest one | Story-driven contrarian take: open a 128-character CODA line, then argue that free text (`:86:`) and silent truncation (pacs.008 to MT103) are the real risk, not age; original on HackerNoon | CODA records 21/23, `:86:` line, pacs.008 `Cdtr`, MT103 `:59:` and loss report | own "where meaning lives" flowchart |

The Speaker Deck talk, "Demystifying Banking Formats" (`docs/presentations/slides.md`, 24 slides; upload title and
description in [GOOGLE_SLIDES.md](../presentations/GOOGLE_SLIDES.md)), follows the Dev.to and InfoQ structure: the
stack, one payment, the samples, the code, the pitfalls.
