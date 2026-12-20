# Which parts of the human evolutionary heritage already work in AI, and which does AI not need?

**A map of 173 traits**

Serghei Brinza · Independent Researcher, Vienna, Austria · [ORCID 0009-0006-3605-1434](https://orcid.org/0009-0006-3605-1434)<br>
Series: *AI and Humans: A Comparison of Development and Evolution* · Preprint, version 2, 20 December 2026

[![DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.25134883-blue)](https://doi.org/10.5281/zenodo.25134883)
[![alphaXiv](https://img.shields.io/badge/alphaXiv-preprint-b31b1b)](https://www.alphaxiv.org/pdf/2612.evolutionary-heritage-in-ai-map-of-173-traits)
[![Paper licence: CC BY 4.0](https://img.shields.io/badge/paper-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)

---

AI does not need a chin. It needs working memory, but differently. Usual comparisons of humans and AI measure intelligence; this map covers the whole evolutionary heritage (body, senses, metabolism, emotions, social behaviour, honesty) and asks two separate questions for each trait: does its function already work in AI, and does AI need it at all?

## In short

- **Four functions in five already work, almost none at human level.** For 132 of the 161 traits that have a function, it works at least partly in deployed systems: 82% (95% CI 75–87). Only 2 traits are rated at human level, both with reliability C. The blind check did not confirm one of them; the other did not fall into the sample.
- **The usual answer is "needed, but differently"**, on another substrate or in another form: 71% of trait × role pairs in our coding. A blind second coder gave 53% on a sample where our coding gave 70%; the share lies somewhere between a half and 70%.
- **27 traits are needed by no role, and 16 of them emerge in AI anyway**, for example circumventing a task instead of completing it. In 9 of the 16 what emerges is only an analogue of a process, and the blind check did not cover this mark. The "not needed" register is therefore also a list of what has to be measured.
- **On experience, the gaps differ.** For humans, data on structure is most often missing or limited (10 of 20 traits); for AI, a reliable report (17 of 20). Coded by a single coder, not rechecked.

These shares describe this map and its codebook, not the evolutionary heritage as a whole.

## Links

- Paper (PDF, version 2): [paper/Brinza-2026-Evolutionary-Heritage-in-AI-v2.pdf](paper/Brinza-2026-Evolutionary-Heritage-in-AI-v2.pdf), the same file as the Zenodo record
- Paper (Zenodo, version 2): https://doi.org/10.5281/zenodo.25433372 (all versions: https://doi.org/10.5281/zenodo.25134883)
- Preprint (alphaXiv): https://www.alphaxiv.org/pdf/2612.evolutionary-heritage-in-ai-map-of-173-traits

## Method

Each trait passes through the same projection:

> human trait → its function with the substrate removed → what AI has as of July 2026 → whether it is needed, by whom, and why

| Element | What it records |
|---|---|
| Evidence | 2,440 claims from six knowledge bases (biology, psyche and culture, AI and robots, mechanisms of development, law, syntheses), each with level A–D |
| Embodiment, P0–P4 | P1 human level or above across a broad range of conditions · P2 deployed, but narrower · P3 prototype only · P4 no data · P0 no function of its own |
| Roles | M model · R robot · RP robot-person (a robot with a name, memory and social presence) |
| Verdict | needed · needed differently · not needed |
| Reasons, N1–N7 | e.g. N1 another substrate · N2 evolutionary trade-off · N3 harmful to people · N5 law and society decide · N7 precaution towards the system |

The 173 cards fall into three blocks: body (93), psyche (68), honesty and deception (12).

## Results by block

| Block | Cards | P1–P2 among traits with a function |
|---|---:|---:|
| Body | 93 | 80% (70–87) |
| Psyche | 68 | 85% (74–92) |
| Honesty and deception | 12 | 80% (49–94) |
| **Total** | **173** | **82% (75–87)** |

<p align="center"><img src="figures/figure1_embodiment_by_block.png" width="85%" alt="Embodiment scale P0–P4 across the three blocks"></p>
<p align="center"><em>Figure 1. The embodiment scale across the three blocks, as a share of all cards; numbers are counts of cards. P1 is shown in red.</em></p>

<p align="center"><img src="figures/figure2_verdicts_by_role.png" width="85%" alt="Verdicts needed / needed differently / not needed for model, robot and robot-person"></p>
<p align="center"><em>Figure 2. Verdicts for the three roles. "Not needed" is shown in red.</em></p>

For a robot-person, the question shifts from "is it needed" to "who decides": reason N5 (law and society) appears in 57 pairs for RP and in 7 each for model and robot.

## Reliability

A blind second coder re-rated 40 randomly drawn cards. 95% intervals in parentheses.

| Compared | Agreement | Cohen's κ | Gwet's AC1 |
|---|---:|---:|---:|
| Embodiment scale P | 82.5% | 0.52 (0.20–0.78) | 0.81 (0.66–0.92) |
| Role verdicts (120 pairs) | 78% | 0.61 (0.38–0.80) | 0.70 (0.53–0.86) |
| "Needed in some form" vs "not needed" | 88% | 0.68 (0.41–0.88) | 0.82 |

P2 dominates: a coder who gave P2 to every card would already match 77.5%. Outside P2, agreement is low. The coarse split holds; two boundaries do not yet: "needed" vs "needed differently" in the psyche block, and "differently" vs "not needed" in reproduction.

## Limitations

- The blind check covers only the final ratings, not the function wording, the selection of evidence or the summary statuses.
- Assignment to P3 or P4 is unstable; only the split "works at least partly / does not work" is reliable.
- 117 of the 173 cards contain a norm set by the author; in the psyche and honesty blocks this applies to almost every card (66 of 68 and 12 of 12).
- The shares depend on codebook rules (for example "organ → differently") and on how traits were divided; every trait counts equally.
- The list of traits has no strict criterion for an "evolutionary trait".
- A snapshot: the median date of the data is July 2026.

## Data and code

The register of 173 cards, the full codebook, the packets and both codings of the blind check, the table of disagreements and the analysis scripts will be released openly with a DOI. The underlying knowledge bases will follow as a separate dataset.

## Citation

```bibtex
@misc{brinza2026heritage,
  author    = {Brinza, Serghei},
  title     = {Which parts of the human evolutionary heritage already work in AI,
               and which does AI not need? A map of 173 traits},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25134883}
}
```

## Other papers in the series

*AI and Humans: A Comparison of Development and Evolution*

- **The Second Loop: Durable Correction of Memorized Errors in Frozen Language Models** · [doi:10.5281/zenodo.21845022](https://doi.org/10.5281/zenodo.21845022) · [GitHub](https://github.com/SergheiBrinza/the-second-loop)
- **Human cell types with the oldest and youngest marker genes** · [doi:10.5281/zenodo.25285660](https://doi.org/10.5281/zenodo.25285660) · [GitHub](https://github.com/SergheiBrinza/cell-types-gene-age)
- **Deception as a Shortcut: An Economy Hypothesis Assessed against Evidence from Animals, Humans and Artificial Agents** · [doi:10.5281/zenodo.25430777](https://doi.org/10.5281/zenodo.25430777) · [GitHub](https://github.com/SergheiBrinza/deception-as-a-shortcut)

## Licence

The paper is published on Zenodo under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

All other content of this repository: Copyright © 2026 Serghei Brinza. All rights reserved.
