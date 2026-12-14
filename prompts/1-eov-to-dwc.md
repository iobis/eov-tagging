# EOV spec sheet to DwC Excel

*DRAFT - TESTED WITH CLAUDE*

I've attached an Essential Ocean Variable (EOV) Specification Sheet (GOOS BioEco). Please read through it and create an Excel workbook mapping its requirements to Darwin Core (DwC) terms for publishing data to OBIS, structured so the result can be transformed into a queryable schema for filtering OBIS records — not just documentation.

**Structure:**

* One **Dataset Metadata** sheet covering dataset-level fields (e.g. title, EML-level info, methodology, taxonomic/temporal/spatial coverage)  
* One sheet per **sub-variable** identified in the spec sheet. Each sub-variable sheet should be self-contained and include DwC terms for the Event, Occurrence, and eMoF tables, DNA derived data table when applicable.  
  * Include any relevant identifier fields directly on that sheet (e.g. taxonomic identifiers like scientificNameID, and, where the EOV involves tracking individuals over time, individual-level identifiers like organismID), even if this means repeating the same identifier rows across multiple sheets.

**Row/column format for sub-variable sheets (seven columns):**  
 Field \| DwC Table (occurrence / event / eMoF / etc.) \| DwC Term \| Condition Type \| Minimum \| Desirable \| Ideal

Condition Type must be one of:

* `present` — field just needs to be non-blank. Minimum/Desirable/Ideal cells: `required` or `—`  
* `equals` — field must exactly match one value. Cells: the exact value, or `—`  
* `contains` — free-text field must contain a substring. Cells: the substring, or `—`  
* `one_of` — field must match one of several acceptable values. Cells: semicolon-separated list, or `—`  
* `numeric_threshold` — field's numeric value must satisfy a comparison. Cells: operator \+ number \+ unit, e.g. `<=5 m`, `>=0.8` , or `—`

If a tier's requirement genuinely can't be expressed as one of these (e.g. a conditional rule like "X unless Y"), set Condition Type to `manual_review` and explain the nuance in a note next to the row, rather than forcing an inaccurate condition.

**Handling multiple valid DwC locations for the same requirement:** If a requirement could be satisfied via more than one DwC field/table (e.g. an eMoF `measurementType` containing a keyword, OR an Occurrence `organismQuantityType` exactly matching that keyword), create a **separate row for each alternative**, and label the Field column so the OR relationship is unambiguous (e.g. "Percent Cover Indicator — Option A (eMoF)" / "Percent Cover Indicator — Option B (Occurrence)").

**Taxonomic floor (required for every sub-variable sheet):**

* `scientificName` (Occurrence) must always appear with Condition Type `present`, required at all three tiers.  
* In addition, add a coarse rank filter. CRUCIAL FRAMING: this filter is applied to OBIS records, which are already marine-scoped. The rank you choose therefore only needs to separate this EOV's taxa from OTHER MARINE TAXA in OBIS \- not from all life on Earth. Whether the group is monophyletic at the tree-of-life scale is irrelevant; a rank value that also contains many terrestrial members is still fine, because those members do not appear in OBIS. What matters is only whether a single DwC rank term cleanly picks out this EOV's taxa AMONG MARINE ORGANISMS
  * Procedure: find the coarsest DwC rank (kingdom \> phylum \> class \> order \> family) at which essentially all of this EOV's taxa fall under one value, where that value adds few or no unrelated MARINE taxa. Add it as a row with Condition Type equals (single value), populated identically across all three tiers. The downstream scientificName / AphiaID does the fine refinement, so the floor is meant to be loose — do NOT reject a clean rank just because it spans multiple sub-clades or includes non-marine members.
  * Marine mammals \-\> class \= Mammalia  
  * Seabirds \-\> class \= Aves  
  * Sea turtles \-\> order \= Testudines
  * Seagrasses \-\> order \= Alismatales
  * Corals \-\> class \= Anthozoa  
* Only if the EOV's taxa span multiple ranks EVEN WITHIN THE MARINE SUBSET, such that no single rank value captures them, do one of the following: (a) use Condition Type one\_of with a semicolon-separated list of rank values when there is a small, finite set of clades \- and label which rank the values belong to; or (b) if even that is impractical, state explicitly that no single-rank floor applies and rely on scientificName plus a curated AphiaID checklist. Reserve this "no clean floor" outcome for genuinely multi-rank marine groups, e.g.:
  * Fish (Actinopterygii \+ Chondrichthyes \+ Agnatha)
  * Benthic invertebrates (many phyla)
  * Macroalgae (red \+ green \+ brown lineages, across kingdoms)  
  * Mangroves (several unrelated angiosperm families) \-  
  * Plankton / microbes (polyphyletic)
* It is NOT the right call for vertebrate groups like mammals, birds, or turtles.

**General:**

* Use tier-specific values (not just ✓/—) wherever the underlying requirement actually changes by tier (e.g. a tightening numeric threshold) — but don't invent tier differences where the spec sheet doesn't support them.  
* Flag any ambiguous mappings, terms that don't map cleanly to existing DwC terms, or sub-variable groupings that are unclear in the source document — ask before finalizing rather than guessing.  
* If the spec sheet is incomplete or still in early draft form, note which sections are missing rather than guessing at their content.
