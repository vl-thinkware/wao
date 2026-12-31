# Examples: what WAO can answer

Twenty-two questions about watches, each with its answer and the way to get it: a query, or the shapes for number 21. Most of them start from what
collectors, dealers, watchmakers and cataloguers ask in public guides, forums and museum records, not from what WAO does; those it cannot answer are listed
further down.

**Everything here is invented**: no maker, model, calibre or watch is a real one. The figures are of the usual order, and a real watch may well share some of them.

## The questions

### Know the watch

| No. | Question | How | Answer |
|---|---|---|---|
| 1 | Which parts can make up a case? | [query](questions/01-parts-of-a-case.rq) | [table](questions/01-parts-of-a-case.tsv) |
| 2 | Which dial markings announce tritium? | [query](questions/02-tritium-markings.rq) | [table](questions/02-tritium-markings.tsv) |

### Find and describe a model

| No. | Question | How | Answer |
|---|---|---|---|
| 3 | Which steel watches under 40 mm are automatic? | [query](questions/03-automatic-steel-under-40.rq) | [table](questions/03-automatic-steel-under-40.tsv) |
| 4 | Which models are chronographs, flybacks included? | [query](questions/04-chronographs.rq) | [table](questions/04-chronographs.tsv) |
| 5 | What water resistance is stated for each model, and are its crown and caseback screwed down? | [query](questions/05-water-resistance.rq) | [table](questions/05-water-resistance.tsv) |
| 6 | Which cases are of a precious metal, and which are only plated? | [query](questions/06-solid-or-plated.rq) | [table](questions/06-solid-or-plated.tsv) |
| 7 | What is each part of the plated dress watch made of? | [query](questions/07-materials-by-part.rq) | [table](questions/07-materials-by-part.tsv) |
| 8 | What does the dial of the gold dress watch look like? | [query](questions/08-describe-a-dial.rq) | [table](questions/08-describe-a-dial.tsv) |
| 22 | Which parts are known to have been fitted to chronographs of this reference made in 1970? | [query](questions/22-parts-in-a-year.rq) | [table](questions/22-parts-in-a-year.tsv) |

### Understand a calibre

| No. | Question | How | Answer |
|---|---|---|---|
| 9 | Is each calibre automatic, hand-wound or quartz? | [query](questions/09-movement-types.rq) | [table](questions/09-movement-types.tsv) |
| 10 | Which calibres is Calibre B210 based on, and by which steps? | [query](questions/10-calibre-origin.rq) | [table](questions/10-calibre-origin.tsv) |
| 11 | What changed between Calibre C10 and Calibre C12, which derives from it? | [query](questions/11-what-changed.rq) | [table](questions/11-what-changed.tsv) |
| 12 | In which grades is Calibre S20 made, and what sets them apart? | [query](questions/12-grades.rq) | [table](questions/12-grades.tsv) |
| 13 | Which calibre could this be: automatic, 25.6 mm in diameter, 4.8 mm high, 23 jewels, with a date? | [query](questions/13-identify-a-movement.rq) | [table](questions/13-identify-a-movement.tsv) |
| 14 | Which calibres take the same winding stem as Calibre B210? | [query](questions/14-shared-part.rq) | [table](questions/14-shared-part.tsv) |
| 15 | How is the movement of the pocket watch built: escapement, balance, drive, plates? | [query](questions/15-old-movement.rq) | [table](questions/15-old-movement.tsv) |

### Examine one watch

WAO records what an examination has concluded; it does not conclude. A part that is not listed, or a movement that differs, calls for a question, not for a
verdict.

| No. | Question | How | Answer |
|---|---|---|---|
| 16 | Part by part, what is original on Chronograph no. 1, what has been reworked, and in what state is it? | [query](questions/16-condition-report.rq) | [table](questions/16-condition-report.tsv) |
| 17 | Which watches have a repainted dial or a relumed part, and what luminous material did it carry at first? | [query](questions/17-redone-dials-and-lume.rq) | [table](questions/17-redone-dials-and-lume.tsv) |
| 18 | Are the parts of these chronographs known for the reference, for which years, and for this configuration? | [query](questions/18-right-parts.rq) | [table](questions/18-right-parts.tsv) |
| 19 | Does each watch have the movement that its model calls for? | [query](questions/19-right-movement.rq) | [table](questions/19-right-movement.tsv) |
| 20 | What is marked or engraved on each watch, and on which part? | [query](questions/20-inscriptions.rq) | [table](questions/20-inscriptions.tsv) |

### Check a record

| No. | Question | How | Answer |
|---|---|---|---|
| 21 | Does this record contradict itself? | the shapes, on the last record of [rules.ttl](rules.ttl) | the lines `r:wrong-record` of [rules-results.tsv](rules-results.tsv) |

## What WAO cannot answer

In this version, WAO has nothing to state the answer with:

| Question | Why |
|---|---|
| What luminous material is now on each part, once one of them has been relumed? | A relumed part is known as such, but its new material can only be stated for all the luminous parts of the watch together. |
| Which parts are missing? | A part that is not mentioned is not said to be absent, and nothing states an absence. |
| How worn is each part: scratches, dents, a stretched bracelet, softened lugs, marked screw heads? | The conditions are those of colour and surface that collectors name (patinated, tropical, faded, crazed, and oxidised, which covers rust), without a degree. A polished case is only said to be reworked. |
| Does the watch run, and which functions were tested? | Of the movement of one watch, only its origin, what was done to it, its condition and an engraving can be stated. |
| Do the numbers of the movement and of the case belong together? | A watch has one serial number; the number of its movement and that of its case have no property. |
| Which hallmark is it, for which year, and is it still legible? | The kind of mark is stated, not its office, its date letter nor its state. |
| What metal lies under the plating, and how thick is the gold? | Neither has a property. |
| Which calibre is this unmarked movement, by the shape of its bridges and setting parts, or its size in lignes? | The kind of construction and the dimensions in millimetres are there; the outline of the parts and the size in lignes are not. |
| In how many positions is this grade adjusted? | The adjustment of a grade has no property. |
| Will this bracelet, this crystal or this spare part fit? | The width between the lugs and the kind of attachment are there. The curve of the case, the place of the holes and the dimensions of a part are not. |
| How many of each part are there? | The links do not count: two parts of one design are a single value. |
| In which year was this watch, or this part, made? | Only the equipment of a reference has a period. |
| When was this part introduced, if the source says 'about 1965'? | The word gives no margin, so the start remains unstated; 'circa 1960s' is no better. A decade without 'about' or 'circa', or one of two years, can be stated. |
| Which battery does this calibre take, and with which lift angle is it tested? | Neither has a property. |

These are left to the graph that describes real watches, which imports WAO and adds its own terms:

| Question | Why |
|---|---|
| Who made each part, and under which number? | Makers, their marks and part numbers belong to the graph that describes real watches. |
| How sure is each statement, and on what evidence? | Evidence is left to the graph that describes real watches. |

Prices, owners, service records, boxes and papers are outside its scope.

## The files

| File | Content |
|---|---|
| `watches.ttl` | the data: eleven calibres, nine models, one reference that groups two of them, six individual watches |
| `inferred.ttl` | what the two reference queries add to them: the facts that a grade takes from its calibre, and the movement types |
| `questions/` | the query of each question but number 21 (SPARQL 1.1), and its answer |
| `questions.json` | the list of the questions and of the limits, in English and French, for a program |
| `rules.ttl` | the main reading rules, with cases that follow them and cases that do not |
| `rules-results.tsv` | what the shapes report on `rules.ttl` |

The answers are plain tables: columns separated by tabs, the first line naming them, labels in English. A line may end with empty cells. `ex:`, `wav:`, `wao:` and `r:`
stand for the addresses given at the head of the data files.

## Try them

A query reads the vocabulary, the data and what is inferred, all together. With rdflib, from the root of the repository:

```bash
pip install rdflib pyshacl
python -c "
from glob import glob
from rdflib import Graph
g = Graph()
for f in glob('ontology/*.ttl') + ['examples/watches.ttl', 'examples/inferred.ttl']:
    g.parse(f)
for row in g.query(open('examples/questions/16-condition-report.rq').read()):
    print(*(v or '' for v in row), sep=' | ')
"
```

The shapes find nothing to report on the watches, and report each wrong case of the rules (the second command then ends with an error, as it should):

```bash
pyshacl -s shapes/wao-shapes.ttl -f table ontology/*.ttl examples/watches.ttl
pyshacl -s shapes/wao-shapes.ttl -f table ontology/*.ttl examples/rules.ttl
```

## Ask them of your own data

First compute what is inferred. This writes `your-inferred.ttl`:

```bash
python -c "
from glob import glob
from rdflib import Graph
g, out = Graph(), Graph()
for f in glob('ontology/*.ttl') + ['your-data.ttl']:
    g.parse(f)
inheritance = open('ontology/version-inheritance.rq').read()
while True:
    new = [t for t in g.query(inheritance) if t not in g]
    if not new:
        break
    for t in new:
        g.add(t)
        out.add(t)
for t in g.query(open('ontology/derived-classification.rq').read()):
    out.add(t)
out.serialize('your-inferred.ttl')
"
```

Then put your two files in place of `examples/watches.ttl` and `examples/inferred.ttl`, and your own names where a query names a watch or a calibre (`ex:…`).
The queries expect one `schema:name` per watch, calibre and component, and a label in the language asked for each value of your own vocabulary: without them a line or a
cell is missing.
