# Watch Anatomy Ontology (WAO)

> **To be tried, not yet to be relied on.** The vocabulary was compiled from the sources cited with each concept: no term has been reviewed by a
> watchmaker. An incompatible change always raises the first part of the version number, and an address given up is never used again.

WAO is an open ontology of the watch in general: what a watch is made of, which kinds of parts exist, and how each
part can be made. It is meant as an upper ontology for graphs that describe real watches (brands, references, named
calibres, individual watches), which import it and specialise it.

To see what it can answer, start with [the examples](examples/README.md): "Part by part, what is original on this watch?", "From which calibre does this one
come?", "Does this record contradict itself?"

The vocabulary is bilingual, French and English. The documentation is in English. To browse it: <https://watchanatomyontology.org/>.

## What is here

| Path | Content |
|---|---|
| `ontology/wao.ttl` | classes and properties, measurements included (OWL, with reading rules in the comments) |
| `ontology/vocab-core.ttl` | core vocabulary: the thesaurus of watch parts (SKOS, ISO 25964), the value schemes of the facets, materials, complications |
| `ontology/vocab-taxonomy.ttl` | watch formats, displays, uses and styles |
| `ontology/vocab-individual.ttl` | individual watch module: fitted parts, originality statuses, intervention statuses, conditions (experimental: its terms are `unstable`) |
| `ontology/context.jsonld` | JSON-LD context: write data about watches in JSON |
| `ontology/modules.tsv` | the classes and properties that belong to a module other than the core |
| `ontology/version-inheritance.rq` | reference query: what a version or an execution of a calibre takes from its original calibre |
| `ontology/derived-classification.rq` | reference query: the movement type, computed from the facets and never entered |
| `ontology/calibre-lineage.rq` | reference query: the root or roots of the lineage of each calibre |
| `ontology/lineage-check-*.rq` | three checks beside it: calibres whose states have another origin, loops, links without a type |
| `docs/scope.md` | scope, sorting key, granularity rule, and how facets, measurements and periods are read |
| `shapes/wao-shapes.ttl` | SHACL shapes: check a dataset against the reading rules |
| `examples/` | twenty-two questions with their answers, on invented watches; the main reading rules, right and wrong |
| `CHANGELOG.md` | what each version brings, and its known limits |
| `CONTRIBUTING.md` | how to propose a correction, and the terms for contributions |

## Namespaces

- `https://w3id.org/wao/ont#` for classes and properties (`wao:`)
- `https://w3id.org/wao/vocab/` for concepts and concept schemes (`wav:`)

## Versions and imports

The five Turtle files share one version number, given at the head of each (`owl:versionInfo`). `docs/scope.md`, section 7, says what each part of the number
(`MAJOR.MINOR.PATCH`) means, and `CHANGELOG.md` what each version brings.

Each term says how far its meaning is settled (`vs:term_status`). `unstable`: it belongs to the experimental module, or a question is open, which its editorial note gives.
`testing`: no such question is recorded, but no specialist has reviewed the term. No term is `stable` yet. An `unstable` term changes under the same rule of numbers as any other.

An address without a number gives the latest version. With the number, it gives files that never change: `https://w3id.org/wao/0.1.0/` for the whole,
`https://w3id.org/wao/0.1.0/core` for one file. The terms themselves have no number: `https://w3id.org/wao/vocab/crown` is the crown in every version.

To import the whole of WAO, import `https://w3id.org/wao/`, which holds nothing but the import of `https://w3id.org/wao/taxonomy` and
`https://w3id.org/wao/individual`: each brings the core, which brings the classes and properties, all of the same version. `https://w3id.org/wao/ont` alone gives the facets without their
values. With the core alone, the values of the facets of the two other vocabularies are missing, and the shapes warn about them.

| Address | In a browser | For a program |
|---|---|---|
| `https://w3id.org/wao/` | the website | the import of the whole |
| `https://w3id.org/wao/ont`, `core`, `taxonomy`, `individual`, `shapes` | a page | the file |
| `https://w3id.org/wao/vocab/crown` | the page of the concept | the concept, what points to it, and the names of the terms it cites |
| `https://w3id.org/wao/context.jsonld` | the JSON-LD context | the same; with a number, `https://w3id.org/wao/0.1.0/context.jsonld`, that of one version. The other addresses are not contexts |

A program gets Turtle, JSON-LD or RDF/XML according to its `Accept` header, or by the extension: `https://w3id.org/wao/core.ttl`, `.jsonld`, `.rdf`.

Three tools to know about. rdflib does not follow `owl:imports`: load the four vocabulary files yourself. pyshacl does not follow
those of the data it checks (version 0.40.2): give it the files, as in the command below. Without a connection, Protégé asks for
the imported files: point it to those of `ontology/`.

## Three things to know before reading the data

1. **A facet is read according to its subject.** On a watch configuration, a calibre or a component it is
   universal; on a configuration set it is existential; on an individual watch it is a fact about that watch.
   Each facet declares whether it is alternative, cumulative or mixed (`wao:facetReading`); a mixed facet gives
   the values that exclude one another (`wao:exclusiveValues`). On a configuration, the links are read like the
   facets, except `wao:hasComponent` and `wao:hasDatedFitment`, which say only that some of the watches are so
   equipped. A component that all of them have is given by `wao:alwaysHasComponent`, a sub-property of
   `wao:hasComponent`: a query reads both.
2. **Versions and executions of a calibre inherit.** A child calibre takes from its original calibre the facets and
   the measurements stated on it; the reference query computes this, nothing has to be written in the data.
3. **The movement type is derived.** It is computed from the time base, the energy source and the winding system.

`docs/scope.md`, section 5, gives the full rules.

## Using it with your data

WAO is a vocabulary: it comes with no program. The queries and the shapes are read by standard tools. Always give them the vocabulary, any
extension vocabulary and your data together, because they read the declarations and the hierarchies of WAO.

**The reference queries** (SPARQL 1.1), in this order:

1. `version-inheritance.rq` builds the facts that a version or an execution takes from its original calibre. Add them to the graph and run it
   again, until it adds nothing more.
2. `derived-classification.rq` then builds the movement types.
3. `calibre-lineage.rq` and the three lineage checks list their results. They add nothing, and can be run at any time.

**The shapes** (SHACL) need an engine that supports SPARQL-based constraints. Only pyshacl has been tried:

```bash
pip install pyshacl
pyshacl -s shapes/wao-shapes.ttl -f table ontology/*.ttl your-extension.ttl your-data.ttl
```

`your-extension.ttl` is optional: leave it out if you have none.

A violation contradicts a reading rule; a warning is something to look at, such as a value outside the scheme of its facet. With warnings alone, pyshacl still
says that the data do not conform, unless it is given `--allow-warnings`. Nothing is compulsory: a missing statement is never reported. A misspelt property or
class is not reported either. The shapes follow the inheritance by themselves: the first query is not needed before them. When a number is badly written,
pyshacl first prints error traces, then its report, which names the number.

**In JSON.** `ontology/context.jsonld` is a JSON-LD context: it gives every class and property of WAO its short name.

```json
{
  "@context": [
    "https://w3id.org/wao/context.jsonld",
    { "ex": "https://example.org/watches/" }
  ],
  "id": "ex:field-watch",
  "type": "WatchConfiguration",
  "caseDiameterMm": "39.5",
  "caseMaterial": "wav:stainless-steel",
  "hasPartOfType": "wav:date-magnifier",
  "poweredBy": {
    "id": "ex:calibre-1",
    "type": "Calibre",
    "jewelCount": 25,
    "movementShape": "wav:round-shape",
    "hasPartOfType": ["wav:stop-seconds-mechanism", "wav:ball-bearing"]
  }
}
```

- Write a measurement with a decimal point **between quotes**: `"39.5"`, not `39.5`. A standard JSON-LD processor rewrites a bare `39.5` as `3.95E1`,
  which is not a valid decimal; some tools, pyshacl among them, do not report it. Texts, dates and serial numbers also go between quotes: `"1990"`, `"1990-06"`.
- Use the short name of a property, `caseMaterial`: under `wao:caseMaterial`, the value would be read as a text. A value, on the contrary, keeps its
  prefix: `wav:stainless-steel`. Without it, it is read as a relative address and points to nothing.
- JSON-LD drops a misspelt property without a word, and reads a misspelt class as an address. Compare the keys and the types of your objects with the
  names in `context.jsonld` first.
- To keep the context of one version, give the address that has its number. To work without a connection, copy `context.jsonld` beside your data and write `"context.jsonld"` in place of its
  address. If your tool does not read local files, put the content of its `@context` there instead.
- With other contexts, that of schema.org for instance, put this one last, and write `schema:startDate`, not `startDate`: under the context of schema.org, the
  short name leads to `http://schema.org/`, another address.

To run the shapes, convert the file first:

```bash
python -c "from rdflib import Graph; Graph().parse('your-data.jsonld').serialize('your-data.ttl')"
```

## Sources

Definitions rely first on the *Dictionnaire professionnel illustré de l'horlogerie* (Berner) published online by the
Federation of the Swiss Watch Industry, cited entry by entry, then on standards, manufacturers' documentation and
the specialised press. Each concept lists the sources that were read.

## Licence

© 2026 Thinkware, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may reuse and adapt WAO, commercially too, if you credit
Thinkware. The licence covers the texts of WAO; quotations remain the property of their authors. See `LICENSE.md`.

## Contributing

Corrections are welcome, a watchmaker's first of all: open an [issue](https://github.com/vl-thinkware/wao/issues), not a pull request. [CONTRIBUTING.md](CONTRIBUTING.md) says what helps, and on which terms we
take in a text.
