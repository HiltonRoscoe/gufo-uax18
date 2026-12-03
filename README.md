# gUFO-Unicode Regular Expressions

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/uax18#`. Turtle prefix `uax18`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary.

## Edition

Unicode Technical Standard #18, Unicode Regular Expressions, revision 25, 2025-01-16. Pinned copy: `references/tr18-25.html` (`https://www.unicode.org/reports/tr18/tr18-25.html`). No corrigendum. The undated latest URL is not the pin. The repository description says Unicode Standard Annex #18. The pinned document calls itself a Unicode Technical Standard.

The gate re-extracts that HTML and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. The extraction has 54 sections, no productions, and no RFC 2119 provisions.

## Gate

```powershell
.\ci\gate.ps1
```

On a JDK older than the POM release, pass `-Dmaven.compiler.release=17`. The POM release stays 25.

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` and `cq/conformance-cq.ttl` are the question lists. A negative is an inconsistency probe. A phase passes only when all of them pass. The sibling checkout `../gufo-markup` supplies the markup import.

Definitions in the Turtle are original wording. `uax18:specQuote` is declared and unused.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/tr18-25.html          pinned edition
ontology/foundational.ttl        spine. Imports gUFO and markup. No domain class
ontology/foundational-abox.ttl   the host publication
ontology/conformance.ttl         levels, requirements, core properties, newline sequences
ontology/conformance-abox.ttl    the publication states the one rule-set
ontology/references.ttl          citation record. Not loaded by the reasoner
ontology/clauses.ttl             leaf manifest
ontology/coverage.ttl            one Coverage- entry per leaf
cq/                              competency questions the gate executes
docs/clause-map.md               clause to phase map
```

The spine does not import UAX #15, the citation vocabulary, or ABNF. UAX #15 is a citation of a different edition. See `docs/clause-map.md`.
