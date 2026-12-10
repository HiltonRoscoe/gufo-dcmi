# Clause-to-phase map

DCMI Metadata Terms, a DCMI Recommendation issued 2020-01-20. Document identifier `http://dublincore.org/specifications/dublin-core/dcmi-terms/2020-01-20/`. The tracked copy is `references/dcmi-terms-2020-01-20.html`, the specification body. The site chrome around that body is not a clause.

The fifteen-element set and the DCMI Type Vocabulary are sections 3 and 7 of this edition. They are encoded here. No second ontology is imported for them.

## How this ontology refers to others

These rows are copied into the comment of `ontology/foundational.ttl` before the class axioms. gUFO and markup are imports, not rows in this table.

| Construct | Row | Where it is written |
|---|---|---|
| gUFO | Import | Spine. Not a reference-table row. |
| markup | Import | Spine. Publication, formal language, constraint, violation, amends, and alignsWith stay there. Not a reference-table row. |
| DCMI Metadata Terms, 2020-01-20 | Subject edition | `dcmi:DcmiMetadataTerms2020`, a `markup:NormativePublication`, and explicitly not a `markup:Recommendation`. That class means a W3C Recommendation. |
| DCMI metadata vocabulary | New class `dcmi:MetadataVocabulary` | Narrowing of `markup:FormalLanguage`. No owner axiom is false of this class. |
| Term, property, class, syntax encoding scheme, vocabulary encoding scheme | New classes under `dcmi:Term` | Abstract individuals. The four kinds are pairwise disjoint. |
| Fifteen element properties | `dcmi:ElementProperty` | Disjoint from `dcmi:LiteralRangedProperty`. The recommendation states no formal literal range for the element namespace. |
| Literal-ranged properties | `dcmi:LiteralRangedProperty` | The literal IRI is an annotation, not `rdfs:range`, and `rdfs:Literal` is not declared here. |
| Class hierarchy in the recommendation | `dcmi:narrowsClass` | Not `rdfs:subClassOf`. Location, period, and jurisdiction are not one particular, and the type vocabulary includes an occurrence. `gufo:categorizes` is not used. |
| ISO 15836-1:2017 and ISO 15836-2:2019 | T4 | `markup:ReferencedPublication`. No ontology. Not `markup:InternationalStandard` on the DCMI document. |
| DCMI Namespace Policy | T4 | `dcmi:namespacePolicy`. No ontology. |
| RDF and RDFS, including `rdfs:Literal` and `rdfs:Class` | T4 | `gufo-rdf11-owl2` has no repository and is not an owner. No import. No declared `rdfs:Literal` or `rdfs:Class`. Agent Class's superclass is `dcmi:rdfSuperclassUri`. |
| DCMI Abstract Model, 2007-06-04 | T4 | Cited from `memberOf`. No ontology. |
| RFC 3986, January 2005 | T5 | Same document as the URI ontology, edition "RFC 3986, STD 66, January 2005". Spine imports `https://hiltonroscoe.com/ns/gufo/uri#`. `dcmi:URI` uses `uri:URI` as `dcmi:valueClass`. No second URI class. No owner axiom is false of that use. |
| RFC 5646, September 2009 | T5 | Same construct as `bcp47:LanguageTag` in `https://hiltonroscoe.com/ns/gufo/bcp47#grammar`. Spine imports that grammar. `dcmi:RFC5646` uses `bcp47:LanguageTag` as `dcmi:valueClass`. No second language-tag class. |
| RFC 4646, RFC 3066, RFC 1766 | T2 | Earlier language-tag editions. The grammar models RFC 5646, September 2009, not those editions. Citation records are in `ontology/references.ttl`, which the reasoner does not load. Those schemes do not use `bcp47:LanguageTag`. |
| W3C date-and-time note, ISO 8601, EDTF | T4 | `gufo-rfc3339-datetime` models RFC 3339, a different document, and is not imported. |
| Historical DCMI Terms URL, Dublin Core Metadata Element Set 1.1, DCMI Type Vocabulary of 2010-10-11 | T4 | Earlier publications of parts this edition states. Citation only. |
| FOAF maker | T4 | `dcmi:notedEquivalentUri` on creator. Not `owl:equivalentProperty`. |
| DDC, LCC, LCSH, MeSH, NLM, TGN, UDC, IMT, ISO 3166, ISO 639-2, ISO 639-3, Box, Period, Point | T4 | Scheme individuals stay in this namespace. No family ontology of those editions. |
| `http://purl.org/dc/terms/Extent` on the format term | Annotation | The recommendation names that URI and this edition does not define a term for it. `dcmi:notedRangeUri`. |

`markup:alignsWith` is not used. A second language-tag class is not opened merely to align the older schemes.

## Phases

| Phase | What it covers |
|---|---|
| P1 | The document, the table of contents, the indexes, section 1, the references inside section 1, and the bibliography. |
| P2 | Sections 2 through 8 and each term under them. |

Parents that only open a list of terms are not leaves: `index-of-terms` and `section-2` through `section-8`. `main-content` and `section-1` are leaves because their openings identify the recommendation and define the term attributes. Every other extractor section is a leaf.

| Leaf | Phase | Status | Addressed by |
|---|---|---|---|
| `main-content` | P1 | encoded | `dcmi:DcmiMetadataTerms2020` |
| `table-of-contents` | P1 | recorded | The headings are a navigation list. The rationale names no term and no constraint. |
| `index-properties-terms`, `index-properties-elements` | P1 | encoded | `dcmi:PropertyTerm` |
| `index-ves` | P1 | encoded | `dcmi:VocabularyScheme` |
| `index-datatypes` | P1 | encoded | `dcmi:SyntaxEncodingScheme` |
| `index-classes`, `index-dcmitype` | P1 | encoded | `dcmi:ClassTerm` |
| `index-dcam` | P1 | encoded | `dcmi:Term` |
| `section-1` | P1 | encoded | `dcmi:DublinCoreTerms` |
| `section-references` | P1 | encoded | `dcmi:iso15836-1` |
| `section-9` | P1 | encoded | `dcmi:bib-accrual-method` |
| each term id in sections 2 through 8 | P2 | encoded | the individual `dcmi:{id}` |

The full leaf list is `ontology/clauses.ttl`. Coverage is `ontology/coverage.ttl`. One entry per leaf. Predicates are the `cov` vocabulary at `https://hiltonroscoe.com/ns/gufo/coverage#`. Coverage local names use `Coverage-`. Clause local names use `Clause-`.

## Leaf rules

- A numbered section with no child section is a leaf.
- The opening of a section that has children is its own leaf when that opening states the document or the term attributes. That is `main-content` and `section-1`.
- Status is `encoded` or `recorded` in this ontology. No leaf is `not-applicable`.
- `recorded` needs `nonAxiomatizationRationale`. The provisions table is empty, so no requirement sentence is closed by a rationale.
- Pin the edition in `references/` before adding a leaf. The gate re-extracts each HTML, XHTML, XML, and text file there.
- Competency questions live in `cq/foundational-cq.ttl` and use `https://hiltonroscoe.com/ns/gufo/cq#`. A negative is `cq:form` `inconsistency` or `disjoint`. An expected count of 0 does not pass.

## Terms and tokens

A term individual is one vocabulary entry, an abstract individual. It is not the resource a description is about. `dcmi:date` and `dcmi:elements11-date` are two entries. The first is literal-ranged and narrows the second. The publication is an object. The vocabulary is a formal language. Those are not the same individual.
