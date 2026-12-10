# gUFO-DCMI Metadata Terms

A gUFO specification ontology. Namespace `https://hiltonroscoe.com/ns/gufo/dcmi#`. Turtle prefix `dcmi`.

The gate is `com.hiltonroscoe.gufo:gufo-harness`. This repository does not vendor gUFO or the gUFO shapes. `Bundled.gufoOntology()` and `Bundled.gufoShapes()` supply them. Manifest and registry terms are `https://hiltonroscoe.com/ns/gufo/coverage#`, prefix `cov`, from `com.hiltonroscoe.gufo:gufo-coverage`. Clause and coverage individuals stay in this namespace. The spine declares `cov:clauseNumber` and does not import the vocabulary. Glossary generation, content-model automata, and infoset lowering are not part of the harness.

## Edition

DCMI Metadata Terms, a DCMI Recommendation issued 2020-01-20. Document identifier `http://dublincore.org/specifications/dublin-core/dcmi-terms/2020-01-20/`. The pinned copy is `references/dcmi-terms-2020-01-20.html`, the specification body of that recommendation. The fifteen-element set and the DCMI Type Vocabulary are sections of this edition, not separate ontologies.

The board mark for this text is free-to-copy. The archetype copyright value is `original`. The gate re-extracts each `.html`, `.htm`, `.xhtml`, `.xml`, and `.txt` file in `references/` and compares it with `ontology/extracted-manifest.txt` and `ontology/provisions.tsv`. This edition has no uppercase RFC 2119 requirement keywords, so the provisions table is empty. `gufo-harness-html` is already a test dependency.

The ontology is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The pinned recommendation remains Dublin Core Metadata Initiative text.

Terms are abstract individuals in this namespace. `dcmi:URI` uses `uri:URI` from `https://hiltonroscoe.com/ns/gufo/uri#`. `dcmi:RFC5646` uses `bcp47:LanguageTag` from `https://hiltonroscoe.com/ns/gufo/bcp47#grammar`. This ontology does not declare a second URI class or a second language-tag class. Class terms are not subclasses of one gUFO particular: `dcmi:narrowsClass` records the recommendation's subclass link.

## Gate

```powershell
.\ci\gate.ps1
```

The gate is the OWL 2 DL profile, HermiT consistency and coherence, gUFO SHACL, the competency catalog, and a coverage entry for every leaf. `cq/foundational-cq.ttl` is the question list. A negative is an inconsistency probe or an asserted `owl:disjointWith`. The sibling checkouts `../gufo-markup`, `../gufo-rfc3986-uri`, and `../gufo-bcp47-langtags` supply the imports. `ci/upstream.lock` names those repositories at `main`.

Definitions in the Turtle are original wording. `dcmi:specQuote` is declared and unused. `ontology/references.ttl` holds citation records and is not loaded by the reasoner.

When the gate fails, use `skills/ontology-inconsistency-triage/`. Fix a modeling error. Stop when the specification text does not force the reading.

## Layout

```
references/                    pinned edition body
ontology/foundational.ttl      spine. Imports gUFO, markup, the URI ontology, and the language-tag grammar
ontology/foundational-abox.ttl publication, vocabulary, namespaces, and cited works
ontology/terms.ttl             one individual for each term in sections 2 through 8
ontology/references.ttl        citation record, not reasoned
ontology/clauses.ttl           149 sections, 141 leaves
ontology/coverage.ttl          one Coverage- entry per leaf
ontology/extracted-manifest.txt  re-extraction of references/
ontology/provisions.tsv        requirement rows from that extraction
cq/                            competency-question catalogs the gate executes
docs/clause-map.md             clause to phase map
tests are under src/test/java
skills/ontology-inconsistency-triage/
ci/gate.ps1
```

The clause map is `docs/clause-map.md`. Reference decisions are in the spine comment before the class axioms. Modules of this specification import the spine. Do not add classes to another specification's namespace.

## Event-B

This ontology stays in OWL. No Event-B artifact is added.
