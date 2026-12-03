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

## Event-B

`skills/eventb-spec-reading/` reads the pinned edition. The closure document for a sentence is the ontology that declares the term the clause addresses. For the introduction, the conformance clause, and the core properties, that document is `https://hiltonroscoe.com/ns/gufo/uax18#conformance`. It imports the spine, gUFO, and markup. It does not import UAX #15 or any other cited annex.

Those three clauses are classifications. Level 1 and Level 2, the seventeen requirements, the one rule-set, and Any, Assigned, and ASCII are closed enumerations. They have no before-state and no after-state. They stay in the conformance module. `eventb/behavior-coverage.ttl` marks them `left-in-owl`.

The matching clauses do not address a class, and no class carries their clause number. `https://hiltonroscoe.com/ns/gufo/uax18#` and `https://hiltonroscoe.com/ns/gufo/uax18#conformance` are both listed, and neither is the closure document. A machine is not written for them. The sentences are `recorded`:

- Sample syntax, hex spelling, and the Annex F parser are illustrations. Another spelling is acceptable.
- Closing a character class under case has four declared policies. Full case-insensitive matching was removed from RL2.4, and a mixed treatment is still allowed.
- End-of-line matching has three readings. Numbering the first line, multiline mode, and whether CRLF is one character are not fixed. The eight newline sequences stay an enumeration in OWL. They are not copied into a context, because that class does not carry clause `1-6-line-boundaries`.
- An isolated surrogate may be matched and need not be. A surrogate pair counts as one code point, and a code point is not a class in this closure.
- Canonical equivalence may be NFD or NFKD. The decomposition is the UAX #15 ontology, which is not imported. The cited edition is the undated latest. Normalizing before a hex match is optional.
- Extended grapheme clusters are UAX #29, and the text also prefers CLDR boundaries. Default word boundaries are UAX #29. Neither is imported.
- Property values, names, scripts, and blocks are the character database and UAX #24, #34, and #44. None of those ontologies is imported.
- Subtraction and intersection produce a character class this closure does not declare. Full complement of strings is optional, an implementation may throw, and the complemented set is infinite.
- Optional properties come from UTS #10, #35, #39, #46, and UTR #51. Level 1 and Level 2 do not require them.
- Annex B no longer states a collation step.

There is no `eventb/<name>/*.camille` development, so there is no Rodin proof. The registry does not import the conformance module, and no reasoned module imports `https://hiltonroscoe.com/ns/gufo/eventb-coverage#`. No Rodin save is committed.
