# QUIC-Fire: research and citation context

The 2020 paper establishes the rapid coupled approach. The 2026 Camp Swift comparison provides a later evaluation and discusses parameterization and version-specific limitations; retain those distinctions in benchmarks.

## Reviewed starting points

- [2020 model paper](https://doi.org/10.1016/j.envsoft.2019.104616)
- [LANL publication record](https://laro.lanl.gov/esploro/outputs/journalArticle/QUIC-fire-A-fast-running-simulation-tool-for/9916362279903761)
- [2026 FDS / QUIC-Fire evaluation](https://doi.org/10.1071/WF25104)

## Seed publications

These are the explicit starting works for the network below. They include model
descriptions and selected later applications or evaluations, where listed.

- [QUIC-fire: A fast-running simulation tool for prescribed fire planning](https://doi.org/10.1016/j.envsoft.2019.104616) — Rodman Linn; Scott L. Goodrick; Sara Brambilla; Michael J. Brown; Richard S. Middleton; Joseph J. O’Brien; John Kevin Hiers (2019).
- [Fire Dynamics Simulator and QUIC-fire simulations of the 2014 Camp Swift experiments](https://doi.org/10.1071/wf25104) — William Mell; Derek J. McNamara; X. Sánchez-Monroy; Anthony Bova (2026).

## Search scope and coverage

Source review: **2026-12-04**. Metadata retrieved: **2026-12-04T18:27:27.878324+00:00**.

Discovery used model names, developer documentation and primary publication titles.
The reproducible citation search resolves the listed seeds in OpenAlex, retrieves
their indexed references, and pages through every result of `filter=cites:SEED_ID`.
Crossref DOI lookups additionally preserve deposited reference lists in the JSON.

| Seed | OpenAlex references | Crossref deposited references | Citing records captured / query total |
| --- | ---: | ---: | ---: |
| [2019 · W2998143009](https://openalex.org/W2998143009) | 54 | 61 | 167 / 167 |
| [2026 · W4416675160](https://openalex.org/W4416675160) | 22 | 47 | 3 / 3 |

Across these seeds: **72 distinct indexed references**,
**168 distinct indexed citing works**, and **245 directed citation edges**.

This is a **one-hop citation neighborhood**, not an exhaustive bibliography of the
model or a recursive expansion of every cited paper. Zero references means no
references were supplied by that index, not that the source has no bibliography.
OpenAlex headline citation counts may differ from its retrievable query results;
both values are retained in the snapshot. Non-DOI reports, manuals, unresolved
references and recently published works may be missing. Crossref references are
deposits and are not all resolved to OpenAlex graph nodes.

Citation links are index assertions. They do not establish that a paper used the
simulator, independently validated it, or endorsed its performance. Check the
original source and tested configuration before using a work as scientific evidence.

## Download the complete captured records

- [Indexed references (CSV)](research/references.csv)
- [Indexed citing works (CSV)](research/citing-works.csv)
- [Seeds, works, directed edges, counts and Crossref reference deposits (JSON)](research/citation-network.json)

The CSVs contain all unique OpenAlex works captured in each direction; the JSON
preserves which seed cites, or is cited by, each work. Crossref-only reference
strings appear in the JSON rather than being silently omitted or guessed.

## A sample of recent citing literature

The following is an automatically selected discovery sample of up to eight records,
ordered by publication year and title. It is not a quality ranking or a manually
verified list of model applications. The downloads retain the complete captured set.

- [duet-tools: A python package for interacting with the DUET program](https://doi.org/10.1016/j.softx.2026.102686) — Niko J. Tutland (2026).
- [Wildland Fire Science and Applications for NASA’s 2028– 2037 Decadal](https://doi.org/10.22541/essoar.15007598/v3) — Madeleine Pascolini‐Campbell; Jun Wang; Nancy H. F. French; Juha Aalto; Kristen Allison; Janine A. Baijnath‐Rodino; Genevieve Biggs; Adrián Cardíl; Philip E. Dennison; Clayton Drew Elder; António Ferraz; Julia Gottfriedsen; Joanne V. Hall; Asher Harris; John Kevin Hiers; Simon J. Hook; Virginia Iglesias; Christine Lee; Amanda M. Lopez; Yunling Lou; Andrew Thomas Hudak; Hussam Mahmoud; Mary Ellen Miller; Kimberley R. Miner; Max A. Moritz; Douglas C. Morton; Kurtis J. Nelson; Aaron Piña; Helen Mills Poulos; Brendan M. Rogers; Pablo E. Saide; Alistair M. S. Smith; Mikhail A. Sofiev; Daniel J. Sousa; Jens T. Stevens; James O. F. Thompson; Martin J. Wooster; Marta Yebra (2026).
- [Wildfire Probabilistic Risk Assessment: Methodology and Applications in Power Utilities](https://doi.org/10.2139/ssrn.7422683) — Tarannom Parhizkar; Ali Mosleh (2026).
- [The wildfire problem – a path forward](https://doi.org/10.1016/j.firesaf.2026.104744) — Sara S. McAllister (2026).
- [The 2014 Camp Swift Fire experiments: a FAIR, spatiotemporally integrated dataset for evaluating 3D fire models](https://doi.org/10.1071/wf25139) — Derek J. McNamara; William Mell; Alexander Maranghides; Karen Ridenour (2026).
- [Spatio-temporal modeling and extrapolation of censored wildland fire intensity and fuel measurements](https://doi.org/10.1007/s10651-026-00758-x) — Jedidiah O. Lindborg; David B. Hitchcock; John M. Grego; Eva Louise Loudermilk; Joseph J. O’Brien (2026).
- [Spatial Modeling of Forest Attributes](https://doi.org/10.5772/intechopen.115078) — L. Lee Bennett; Camilla Da Silva; Jeff B. Boisvert (2026).
- [Slope–Wind Coupling Effects on Fire Behavior and Emission Dynamics During Prescribed Burning in Mountainous Yunnan Pine Forests](https://doi.org/10.3390/fire9040155) — Tengteng Long; Yun Liu; Xiaohui Pu; Zhi Li; Shun Li; Qiuhua Wang; Li Han; Ning Lu; Leiguang Wang; Weiheng Xu (2026).

## Reuse and refresh

OpenAlex supplies its metadata under [CC0](https://docs.openalex.org/additional-help/faq).
Crossref bibliographic metadata is generally reusable; deposited reference strings
may have third-party terms. Article full text, figures, simulator code and model
datasets retain their own rights. No article full text or model data is included.

The reviewed seed catalog and explicit refresh script live in the
[administration repository](https://github.com/Burnament/administration-).
See its `docs/model-catalog.md` for the command, coverage gaps and review procedure.
Refresh does not run during site builds. [Model assumptions and integration status](model.md)
remain separate from bibliographic discovery.
