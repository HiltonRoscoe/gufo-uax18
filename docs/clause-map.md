# Clause map

Unicode Technical Standard #18, Unicode Regular Expressions, revision 25, dated 2025-01-16. This version is `https://www.unicode.org/reports/tr18/tr18-25.html`. The undated latest URL is the same revision today and is not the pin. No corrigendum is in force. The repository description still says Unicode Standard Annex #18. The pinned document does not use that name, and this ontology does not invent an annex edition. Unicode 16 appears as an example in the text. The revision does not track one Unicode version. The bibliography says "the latest version" of the Unicode Standard.

The pinned copy is `references/tr18-25.html`. The extractor reports 54 sections, 0 productions, and 0 provisions. Requirement keywords in the text are lowercase, so the RFC 2119 extractor records none.

## How this ontology refers to others

| Construct | Row | Where it is written |
|---|---|---|
| gUFO | Import | Spine |
| markup | Import. The only queue edge | Spine. Publication, formal language, constraint, and `defines` stay there |
| This UTS, revision 25 | The pin, this ontology | `uax18:uts18` |
| The Unicode Standard, latest | T4 | `ontology/references.ttl` |
| UAX #44, undated latest | T4 | citation record |
| UAX #15, undated latest | T2. Modeled edition is revision 58, 2026-08-12, Unicode 18.0.0, namespace `https://hiltonroscoe.com/ns/gufo/uax15#` | citation record. Not an import. Not a subclass. No `alignsWith` |
| UAX #29, #24, #14, #31, #34, #38 | T4 | citation record. Empty repositories are not modeled editions |
| UTR #51, UTS #10, #35, #39, #46 | T4. Optional property sources | citation record |
| POSIX locale chapter, Perl | T4 | citation record |
| RFC 5234 | Not a reference of this text | no row, no import |
| ISO/IEC 10646 | Not a reference of this text | no row |

The citation module imports `https://hiltonroscoe.com/ns/gufo/citation#` only. The reasoner does not load it.

## Phases

| Phase | Module | What it states |
|---|---|---|
| P1 | `ontology/foundational.ttl` | Spine. No domain class. The host publication is `uax18:uts18` |
| P2 | `ontology/conformance.ttl` | Two levels, seventeen requirements, three core properties, eight newline sequences, one rule-set |

## Non-leaves

These sections have children and do not themselves state a closed inventory:

- `unicode-regular-expressions` (title wrapper)
- `1-basic-unicode-support-level-1`
- `2-extended-unicode-support-level-2`

## Encoded leaves

| Clause | Term |
|---|---|
| `unicode-technical-standard-18`, `status` | `uax18:uts18` |
| `0-introduction`, `0-2-conformance` | `uax18:ConformanceLevel` |
| `0-2-conformance` | `uax18:ConformanceRequirement`, `uax18:RegularExpressionConformance` |
| `core-properties` | `uax18:CoreProperty` |

Level 1 requires version identification and RL1.1 through RL1.7, including RL1.2a. Level 2 requires those and RL2.1 through RL2.7. The partial-claim clause is in the requirement enumeration and is not required by either level. Level 3 was withdrawn and is not a member. `uax18:NewlineSequence` names the eight sequences in section 1.6. That leaf stays recorded: end-of-line matching still has several options, and UAX #14 is a different algorithm, so the class does not carry `cov:clauseNumber` `1-6-line-boundaries`.

## Recorded leaves

Sample syntax (`0-1-notation`, `0-1-1-character-classes`, property syntax, Annex F and its parser sketches) is not a required language. Property values, scripts, blocks, names, case tables, and word and grapheme boundaries stay in the character database or in an annex that has no modeled edition. Canonical equivalence cites UAX #15 and is not restated. Set complement over strings is infinite. Optional properties are not required at Level 1 or Level 2. Level 3 and Annex B are withdrawn. The summary, contents, examples, acknowledgments, and modifications state no rule an implementation has to meet.

Each recorded rationale is in `ontology/coverage.ttl`.
