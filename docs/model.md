# QUIC-Fire: model and integration guide

QUIC-Fire was developed at Los Alamos and with collaborators as a faster tool for prescribed-fire planning that retains interactions between three-dimensional fuel structure, wind and fire.

## Formulation and scientific context

The 2020 paper couples the rapid QUIC-URB wind solver to the Fire-CA cellular fire model. Parameterized processes reduce computational expense relative to detailed CFD fire models.

The 2020 paper establishes the rapid coupled approach. The 2026 Camp Swift comparison provides a later evaluation and discusses parameterization and version-specific limitations; retain those distinctions in benchmarks.

## Inputs and outputs

**Inputs.** Three-dimensional fuel density, moisture and geometry; terrain and ambient winds; ignition sequence; domain, resolution and model-specific physics settings.

**Outputs.** Time-dependent fuel consumption, fire and wind fields, depending on release. Define a burned/consumed threshold and vertical aggregation before extracting two-dimensional perimeters.

## Scope and limitations

Rapid wind and fire parameterizations are not full Navier–Stokes combustion simulation. Demonstrations against FIRETEC and specific burns must not be presented as universal validation.

Published evaluation belongs to the scenario, implementation and observations tested.
The synthetic square example in this repository checks interchange mechanics; it is
not a QUIC-Fire simulation or a measure of predictive accuracy.

## Obtain and verify the engine

Obtain an authorized QUIC-Fire release and matching manual, reproduce a small supplied case, then pin input-deck format and output readers. Input-generation helper packages are separate from the simulator.

**Access and rights.** Published evaluations describe a license agreement for QUIC-Fire access. Confirm current distribution and container redistribution terms with the custodian; public helper software does not confer engine rights.

These are upstream setup requirements, not an automated installation supplied here.
Keep the simulator separate from the shared Python contract package. The baseline
container currently runs contract tools only.

## Burnament adapter boundary

Use `quic-fire` as the `model_id` in a genuine QUIC-Fire run manifest. Keep
`model_id: synthetic` in the shared example so that a fixture cannot be mistaken for
model evidence. Record the engine version/commit, executable checksum, complete
configuration, hardware, runtime and input provenance for real runs.

1. Prepare the native inputs described above; retain source, access method, format,
   license, required citations, units and checksums. No model data is downloaded by
   this documentation update.
2. Run a documented upstream reference case and preserve its logs before adapting
   a tournament scenario. Record numerical resolution and any configuration changes.
3. Convert the native output to cumulative burned-area polygons at the requested
   elapsed seconds. Declare CRS, no-data handling, threshold, holes and boundary
   clipping. Never substitute an intensity or probability map for burned area.
4. Validate the resulting manifest and polygons with the [shared contract](contract.md),
   then return a provenance-preserving bundle through [coordination](coordination.md).

**Current implementation:** shared validation, polygon normalization and request/return
handling exist. Native QUIC-Fire execution and an end-to-end QUIC-Fire adapter have not
been implemented or scientifically validated here.

The template also carried an [ELMFIRE historical importer](elmfire-import.md).
It is retained as inherited tooling and is not a native adapter for this model.

## Authoritative starting points

- [2020 model paper](https://doi.org/10.1016/j.envsoft.2019.104616)
- [LANL publication record](https://laro.lanl.gov/esploro/outputs/journalArticle/QUIC-fire-A-fast-running-simulation-tool-for/9916362279903761)
- [2026 FDS / QUIC-Fire evaluation](https://doi.org/10.1071/WF25104)

[References and citing literature](literature.md) record the seed publications and
the scope of the citation search. Sources reviewed on 2026-12-04.
