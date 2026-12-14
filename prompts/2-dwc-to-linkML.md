# LinkML transformation

*DRAFT - TESTED WITH CLAUDE*

I've attached an Excel workbook containing the Darwin Core (DwC) term mapping for an EOV. It has a Dataset Metadata sheet (prose-based, documentation only — not queryable) and one sheet per sub-variable, each with columns Field / DwC Table / DwC Term / Condition Type / Minimum / Desirable / Ideal. Condition Type is one of `present`, `equals`, `contains`, `one_of`, `numeric_threshold`, or `manual_review`. Please transform the sub-variable sheets into a single LinkML schema (YAML) for this EOV, structured so it can drive a real OBIS query.

**Exclusions:**

* **Exclude `taxonID` entirely** — do not create a slot for it, even if present in the source workbook. It is not commonly populated in OBIS.  
* **Excludeprogramme-level / multi-record manual\_review rows.** If a row's Condition Type is manual\_review and it describes a property of a monitoring **programme or dataset over time or space** — something you would evaluate by aggregating or comparing across many records rather than checking on a single OBIS record — do not create a slot for it. This covers, among others:  
  * temporal cadence / repeat-sampling frequency (e.g. "Decadal / Annual / Seasonal" describing how often a site is resampled), and  
  * spatial survey-design / coverage-extent rows (e.g. "a repeatable survey area / multiple repeatable survey areas / covering the range of the population" describing the geographic extent of the survey design).

  These describe a property of a monitoring programme, not a single OBIS record, and belong in downstream query logic rather than this schema. NOTE the boundary: a manual\_review row that IS checkable on a single record (e.g. a conditional rule about one field's value, "X required unless Y is present") should still become a slot — only drop the rows whose evaluation inherently spans multiple records.

* **Exclude the Dataset Metadata sheet from query logic.** Model it as a `DatasetMetadata` class with a `dataset_metadata` slot on the top-level EOV class for documentation purposes, but give its slots an annotation `queryable: false` instead of condition-type annotations — the OBIS Parquet export has no EML, so nothing on that sheet is queryable.

**Structure:**

* A top-level EOV class containing `dataset_metadata` (range: `DatasetMetadata`) and a multivalued slot referencing the sub-variable classes  
* One class per sub-variable sheet  
* A shared mixin class for slots that recur **identically** (same condition type, same values, at every tier) across multiple sub-variable sheets. Identify this set by checking the actual condition\_type \+ tier values per slot, not just by slot name — only include a slot if both are identical everywhere it appears.  
* For slots that share a `slot_uri` across classes but differ in condition\_type or tier values (e.g. a term that's `contains` in one sub-variable and `manual_review` in another), define the slot once globally and override the differing annotations per class via `slot_usage`, rather than duplicating the slot definition..

**Per-field (slot) mapping — replacing prose with queryable structure:**

* Slot name derived from the DwC Term  
* `slot_uri` pointing to the term in the correct namespace (`dwc:`, `dcterms:`, or `eml:` — flag any term that doesn't resolve cleanly to a real namespace)  
* Annotation `dwc_table` capturing which table the field belongs to (event / occurrence / eMoF / DNADerivedData)  
* Annotation `condition_type` taken directly from the workbook's Condition Type column  
* Per tier (`tier_minimum`, `tier_desirable`, `tier_ideal`), structure the annotation as a small object matching the condition type rather than a plain string:  
  * `present` → `{required: true/false}`  
  * `equals` → `{value: "..."}`  
  * `contains` → `{substring: "..."}`  
  * `one_of` → `{values: ["...", "..."]}`  
  * `numeric_threshold` → `{operator: "<=", value: 5, unit: "m"}`  
  * `manual_review` → `{note: "..."}` \- pull the explanation from the row's Excel comment if one exists. If the underlying reason is that the check requires aggregating or comparing across multiple records (e.g. a repeat-sampling-frequency requirement), say so explicitly in the note, since this needs different query logic than a single-record filter.
* Mark the slot `required: true` at the schema level only if the Minimum tier's condition is non-empty (i.e. `—` at Minimum means schema-level `required: false`)

**Handling OR-alternatives (rows labeled "Option A" / "Option B" etc. for the same requirement):** These represent **OR-of-ANDs**, not a flat OR across every individual field — typically *all* fields within one option must be satisfied together for that option to count, and a record qualifies if *any one full option* is satisfied. Tag every slot belonging to an option with two annotations: `alternative_group: <name>` (shared across all options addressing the same requirement, e.g. `percent_cover_indicator`) and `group_member: <option_id>` (e.g. `A_eMoF`, `B_occurrence`) — distinct per option, shared by every slot within that option. A downstream query generator should AND all slots sharing the same `group_member`, then OR across distinct `group_member` values within the same `alternative_group`.

**Occurrence trait terms that may also live in eMoF:** In OBIS, biological trait and supporting/contextual variables are commonly recorded EITHER as a structured Occurrence field OR as an eMoF measurement, depending on the publisher. For any Occurrence-table slot that represents a measurable trait, supporting variable, or biological fact — e.g. sex, lifeStage, behavior, reproductiveCondition, age, body length/weight, group size — emit BOTH representations as an OR-alternative (using the same alternative\_group / group\_member machinery as above), so the query matches a record carrying the value in either place:

* Option A (occurrence): the original Occurrence slot (slot\_uri dwc:sex, dwc:lifeStage, etc.).  
* Option B (eMoF): measurementType contains the trait keyword \+ measurementValue present (+ measurementUnit only for numeric traits that carry a unit).

Apply the SAME tier values and the same schema-level required flag to both options as the source row. Set alternative\_group to the trait name (e.g. sex) and group\_member to A\_occurrence / B\_emof.

Constraints on this expansion:

* Only do this for trait / measurement / supporting fields. Do NOT generate an eMoF alternative for structural or core terms that never appear in eMoF: identifiers (occurrenceID, eventID, organismID), taxonomy (scientificName, scientificNameID, taxonomic-rank terms such as class/order/family), geography (decimalLatitude, decimalLongitude, coordinateUncertaintyInMeters), or dates (eventDate).  
* If the workbook already supplies explicit Option A / Option B rows for a requirement (e.g. count via individualCount vs eMoF), use those as given and do not synthesize an additional eMoF alternative for the same term.  
* Handle spelling / keyword variants in the eMoF measurementType match — e.g. behaviour vs behavior (a contains substring like "behavio" matches both), or life stage vs lifeStage vs age. Where several distinct keywords are plausible and a single substring won't catch them, use one\_of with the list instead of a single contains substring.

**General:**

* Flag any slot whose condition type seems mismatched with its actual queryability — e.g. a requirement that describes upstream methodology/imagery characteristics rather than anything stored in an OBIS record — and carry this through in the `note` annotation rather than treating it like an ordinary condition.  
* If the workbook has inconsistent condition types for what should be the same kind of requirement, or unclear/missing alternative-group labeling, ask before finalizing rather than guessing.
