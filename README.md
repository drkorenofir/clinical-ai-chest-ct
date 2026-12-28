# What happens when AI can’t score a scan?

**Ofir Koren, MD, FACC, FESC** · [Koren Lab](https://ofirkoren.com/) · [Read the study](https://pubmed.ncbi.nlm.nih.gov/42965552/) · [One-page study brief](Ofir_Koren_Clinical_AI_Case_Study.pdf)

A clinical AI system can perform well on the scans it accepts and still miss cases because it rejects other scans. This interactive demonstration uses a published study of aortic valve calcification on routine chest CT to show how those two estimates differ.

## Explore the study

**[Open the interactive chest CT demo](https://drkorenofir.github.io/clinical-ai-chest-ct/)**

Switch between the two analyses to see which cases count toward sensitivity. Each symbol represents one manually confirmed case. The demo runs in your browser without installation. For offline use, download the repository and open [index.html](index.html).

| Analysis | Cases detected | Confirmed cases counted | Sensitivity | 95% confidence interval |
|---|---:|---:|---:|---:|
| Scans scored by AI | 169 | 172 | 98.3% | 95.0%–99.4% |
| Including confirmed cases on rejected scans | 169 | 188 | 89.9% | 84.8%–93.4% |

The software rejected 56 of 496 scans. Readers could assess 26 of those 56, with 16 positive and 10 negative. The remaining 30 scans had no reliable reference result. Prospective studies would be needed to assess clinical benefit.

## Test a hypothetical assumption

The separate slider assigns between 0 and 30 hypothetical positive cases to scans with unknown status. It divides 169 by the sum of 188 and the selected number. This changes only the illustration. Both published estimates remain fixed.

## Scope and attribution

This educational demonstration contains aggregate counts from a retrospective single-center study. It contains no patient records, clinical images or trained model. It does not process scans or provide clinical advice.

Koren O, Patel V, Wimpfheimer O, et al. [Artificial Intelligence Detection of Aortic Valve Calcification on Routine Noncontrast Chest CT: A Real-World Cohort](https://doi.org/10.1016/j.jacadv.2026.103446). *JACC Advances*, December 2026, 5(12), 103446.

NanoxAI provided software access and technical support without funding this study. Dr. Koren received honoraria from NanoxAI for separate image-labeling and validation work. The publication contains the full disclosures.
