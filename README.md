# eov-tagging

Documentation of the process for identifying, tagging, quantifying and monitoring data in [OBIS](https://obis.org) that is relevant to the Global Ocean Observing System (GOOS) **Essential Ocean Variables (EOVs)**.

This work has grown from the OBIS Data Coordination Group (DCG) 2026 deliverable **D5.4**: *design and document an approach, implementation plan, and timeline to quantify and monitor EOV data within OBIS.*

## Why tag EOV data?

To aggregate, quantify and monitor EOV-relevant data in OBIS, it first has to be explicitly identifiable. Tagging datasets with EOV keywords lets OBIS Nodes, the GOOS BioEco community and other users find EOV data, and supports the development of EOV monitoring data products.

## Approach in brief

- **Dataset-level tagging.** Datasets are tagged with EOV keywords (full GOOS EOV names, possibly later with sub-variables), linked to controlled vocabularies e.g. NERC. A dataset covering several EOVs gets all relevant tags.
- **Tagging criteria.** A dataset qualifies if it contains taxonomic or measurement data for an EOV, includes enough methodological metadata to judge its relevance, and supports at least one EOV sub-variable.
- **Applied in the OBIS pipeline.** Tags will be applied programmatically at ingestion, kept separate from the source EML, so nodes do not have to republish datasets from their IPT. Nodes and Providers can still add EOV tags to their EML. Nodes can also identify EOV-relevant datasets to be tagged.

### Pilot EOVs

The first EOVs are those with clearly defined sub-variables and taxonomic scope:

| EOV | Sub-variables |
| --- | --- |
| Seagrass cover and composition | percent cover, species composition, areal extent |
| Marine mammals abundance and distribution | presence/absence, counts, repeated individual presence (tracking/resights) |

Macroalgae, mangroves, sea turtles and seabirds will follow.

### Tagging workflow

1. Filter OBIS data by EOV-relevant taxonomy.
2. Identify presence records.
3. Check whether measurement records map to EOV sub-variables.
4. Add EOV keywords to qualifying datasets.

Step 3 depends on translating EOV specification sheets into Darwin Core (DwC) criteria. That translation uses AI assistance with human and programmatic validation:

1. Prompt AI to transform EOV spec sheets into DwC terms, then validate the terms by hand.
2. Convert the DwC criteria to a machine-readable format (LinkML), then validate it programmatically.
3. Generate a script that evaluates OBIS data against the LinkML criteria.
4. Check the resulting list of EOV datasets.

## Status

- **April 2026:** API filtering support for EOV tags completed.
- **June 2026:** Seagrass proof of concept completed (reusable AI prompts plus a script to categorise OBIS data). The prompts and code still need refining to identify EOV records accurately.
- **November 2026 (SG-OBIS-14):** The Steering Group asked for a feedback mechanism so nodes are told when their datasets are identified as EOV-relevant, and for tagging to also consider sampling effort, methodological standards and data quality. Extension to marine mammals and the remaining EOVs is proposed for the next DCG workplan.

## Contents

| File | Description |
| --- | --- |
| [monitoringPlan_OBIS.md](monitoringPlan_OBIS.md) | The full D5.4 EOV monitoring plan: background, approach, tagging criteria, challenges, implementation plan, timeline and SG-OBIS-14 notes |
| [spec-sheet-transformation.md](spec-sheet-transformation.md) | Draft guide to turning EOV specification sheets into DwC criteria and LinkML for dataset filtering |
