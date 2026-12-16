# Governing Mixed Heading and Table Extraction Across RDF Layers and SHACL Shapes

**Author:** S.M. Gitandu, BS (*The Peculiar Librarian*)  
**Runtime Harness:** `PECULIAR_NEW_RUNTIME` (`test-mixed-heading-table-rdf-shacl.sh`, `loader.clj`, `spatial-structure`, `content-structure.clj`, `hierarchical-structure.clj`, `tabular-structure.clj`)  
**Canonical Hub:** `[https://peculiarlibrary.com](https://peculiarlibrary.com)`  
**Catalogue Repository:** `[https://github.com/PeculiarLibrarian/PECULIAR_CATALOGUE](https://github.com/PeculiarLibrarian/PECULIAR_CATALOGUE)`

---

## 1. The Failure Mode: Stale Fragment Expectations and Cross-Layer Drift

Financial statement pages pair prominent headings—such as `"Statement of Financial Position"` at `16.0`-point font—with tabular schedules at `10.0`-point font. When a mixed heading/table test harness or extraction pipeline lacks explicit boundary checks:

* **Fragment-count drift:** Token-level segmentation produces `10` content fragments across `7` fixture spans, so an outdated assertion expecting `7` fragments (`:content-section-membership-count`) fails falsely or obscures segmentation behavior.
* **Unverified layer handoffs:** Passing heading discovery or table grid counts without checking both `ContentStructure` and `TabularStructure` SHACL conformance or post-run source provenance can leave structural defects undetected.

---

## 2. The Verification Run: Mixed Heading/Table RDF & SHACL Harness

Updating `test-mixed-heading-table-rdf-shacl.sh` from `7` to `10` token-level content fragments:

```clojure
(check! (= 10 (:content-section-membership-count hierarchy-result))
        "All ten token-level content fragments were assigned to a section")
```

Running `./test-mixed-heading-table-rdf-shacl.sh` against `urn:peculiar:test:mixed-heading-table-document` executes all layers and validates SHACL conformance:

1. **Source Fixture & Loader:** Starts with `1` typographic heading (`16.0`-point font) and `6` table-cell spans (`10.0`-point font), `56` character observations, `7` spans, and `16` existing model triples; materializes `56` unique `TextPositionObservation` resources with contiguous one-based ordinals.
2. **SpatialStructure:** Loads the canonical spatial ontology, processes `1` page and `56` text-position envelopes, and creates the page coordinate system.
3. **ContentStructure:** Produces `10` token-level text fragments (`:status :success`) and passes ContentStructure SHACL validation.
4. **HierarchicalStructure:** Discovers `"Statement of Financial Position"` (`:heading-discovery-mode :text-position-fallback`, `font-size 16.0`, `font-baseline 10.0`, `bold-ratio 1.0`), creates `1` section and `1` `SectionHeading`, resolves all `10` content-section memberships (`{:resolved 10, :span-count 10, :interval-count 1}`), and reaches `3148` model triples.
5. **TabularStructure:** Reconstructs `1` table (`urn:peculiar:test:mixed-heading-table-document#table-1-1`), `3` rows, `2` columns, and `6` cells (`3681` model triples) and passes TabularStructure SHACL validation.
6. **Source Evidence Integrity:** Confirms source observation identities, ordinals, and Unicode strings remain unchanged after pipeline execution.

```text
MIXED HEADING/TABLE FIXTURE SUMMARY
Source observations: 56
Content fragments: 10
Sections: 1
Headings: 1
Section memberships: 10
Tables: 1
Rows: 3
Columns: 2
Cells: 6

ALL MIXED-FIXTURE RDF AND SHACL ASSERTIONS PASSED
```

| Stage / Check | Observed Result | Status |
| :--- | :--- | :--- |
| **Loader & SpatialStructure** | `56` observations, `7` spans, `56` envelopes, page coordinate system | `PASS` |
| **ContentStructure** | `10` token-level fragments; ContentStructure SHACL conforms | `PASS` |
| **HierarchicalStructure** | `1` section, `1` heading (`"Statement of Financial Position"`), `10` memberships (`3148` triples) | `PASS` |
| **TabularStructure** | `1` table, `3` rows, `2` columns, `6` cells (`3681` triples); TabularStructure SHACL conforms | `PASS` |
| **Source Evidence Integrity** | Observation URIs, ordinals, and Unicode unchanged | `PASS` |

* **Scope:** Single-page mixed heading + `3x2` table fixture (`56` observations, `7` fixture spans, `10` token-level fragments) executed via `./test-mixed-heading-table-rdf-shacl.sh`; does not cover multi-page statements, nested multi-level section trees, or TDB2 disk persistence.

---

## 3. Why This Matters for Production & Client Work

* **Deterministic CI baselines:** Aligning fragment expectations (`10` token-level fragments) with actual tokenizer output prevents false failures and keeps regression checks trustworthy.
* **Fail-closed graph governance:** Validating both `ContentStructure` and `TabularStructure` with SHACL alongside post-run source observation checks protects downstream queries and financial assertions from silent structural drift.

---

## 4. Commissions, Audits & Engineering Inquiries

**S.M. Gitandu, BS | The Peculiar Librarian** — Knowledge graph and information systems engineering in Clojure and Apache Jena (`[https://peculiarlibrary.com](https://peculiarlibrary.com)`, `peculiarlibrarian@gmail.com`). Available for execution-backed technical articles (CoderLegion / editorial commissions), scoped structural & SHACL provenance audits (Contra), and knowledge-graph / data infrastructure roles.
