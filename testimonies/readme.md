# Testimony collection

One shared collection supports [The Optasial Atlas: Perdition](../treatisework/optasialatlas_perdition/readme.md) and [The Optasial Atlas: Glory](../treatisework/optasialatlas_glory/readme.md) within He Placed Eternity. It holds acquired accounts, recordings and transcriptions of reported visions, dreams, near-death experiences, and resurrections, along with discovery leads. A testimony involving several realms remains one collection of source versions regardless of which Atlas uses its observations.

## Records

- [POE register](poe_register.tsv): reported experiences or source works, location assessments, and the author's decisions. The historical corpus unit, experience folder and previous phenomena count are retained as historical crosswalks, not fresh evidence.
- [Source register](source_register.tsv): source artifacts, discovery leads, acquisition provenance, checksums, compilation boundaries, edition comparisons, and assignments to POEs.

The collection is organized by **person → distinct reported experience → textual or recorded account/version**. Multiple tellings or translations of one experience are source versions, not new experiences. One source may describe multiple experiences; pipe-separated POE IDs represent those assignments. If an experience boundary is unresolved, leave the assignment blank.

Source IDs are permanent. The register distinguishes `local_source_copy` (retrieved source), `full_or_partial_local_copy` (archived telling), `compilation_extract` (verbatim excerpt from the collector's compilation), `compilation_master` (original compilation), `external_source_link` (publication or other reference), and `discovery_lead` (unresolved discovery entry). Leads are not acquired testimony and do not establish POEs. Paths are relative to this collection.

Two byte-identical mirrors can share one file while retaining their separate source IDs, URLs, and acquisition metadata. Intake counts acquisition records, not independent witnesses or unique file contents.

The original discovery list's unassessed screening values are historical; exceptions are retained in `historical_screening`, not used for author acceptance. The archived research notes below supply the provenance context. The POE register is the only authority on eligibility.

## Supporting notes

- [Compilation provenance](compilation_provenance.md): original extract spans, master checksum, and editorial material.
- [Edition matches](edition_match_register.md): historical publication comparisons and qualifications.
- [Discovery notes](source_discovery_notes.md): unresolved names and attribution rules.
- [Historical testimony tracker](testimony_tracker.md): earlier screening and research history, not operating procedure.

## Verification

Run `python poe_registry.py check` and `python poe_registry.py intake` from the repository root. Intake verifies local file sizes and checksums and compares verbatim compilation extracts against the original master. `incomplete_no_document` means no qualifying testimony document is on hand. `compilation_only` means the collector's excerpt is archived but no separately retrieved source copy is on hand. These states say nothing about the completeness or veracity of a telling.

The [operating charter](../AGENTS.md) governs research and author decisions.
