# Scope of the Watch Anatomy Ontology (WAO)

> What WAO covers, how a concept enters it, and how its facets and its measurements are read.
> The vocabulary was compiled from the sources cited with each concept. **No term has been reviewed by a watchmaker.**
> The version it belongs to is given at the head of each file (§ 7), and in the release notes.

## 1. What WAO is

The open ontology of **the watch in general**: what it is made of, which kinds of parts exist, how each part can be
made. It serves as an upper ontology for the graphs that describe real watches (brands, references, named calibres,
individual watches, evidence): they import it and specialise it.

WAO covers the watch, the pocket watch included. It does not cover clocks. For the smartwatch, it has the format,
not the anatomy. The accessories of an individual watch (box, certificate, extract from the archives) are outside
its scope.

## 2. The modules

| Module | Content | Status |
|---|---|---|
| **Core (anatomy)** | 'Watch parts' thesaurus, facets and their properties, materials, measurements, complications, generic classes, reading rules | Open |
| **Taxonomy** | Formats, displays, uses and styles of watches | Open |
| **Individual watch** | Fitted part, originality statuses, intervention statuses, conditions | Open, experimental: its terms are `unstable` (§ 7) |
| **Extension graph** (outside WAO) | Entities, evidence, curation, named certifications, **appellations specific to one house**, reference-specific markings, rules for data entry and for sources | Specific to each user |

Appellations specific to one house (Parachrom, Triplock, Rolex bracelets…) do not form a module of WAO: they
belong to the extension vocabulary of whoever needs them. The core provides them with a generic parent when an
attested one exists (§ 4).

## 3. The dependency rule

**WAO cites no vocabulary that extends it.** An extension graph cites WAO, never the reverse. This is
verified before each publication: every IRI cited is from WAO or from a reference vocabulary (RDF, RDFS, OWL, XML Schema datatypes,
SKOS, ISO 25964, Dublin Core, PROV, schema.org, QUDT, the W3C vocabulary of term status), or else the address of a
source.

It also holds for texts. A definition or a note refers neither to a property of another vocabulary nor to a
document that the reader cannot open, and it is not a data-entry instruction. A note says what a value designates and
what it covers. It never makes what is known, or what a source says, the condition of a value, and it never
addresses whoever describes: a generic value is 'the thing, with nothing more specified'. It sets no rule of evidence
for a graph: an optional value is called optional, and its absence states nothing. The note of a scheme may say what a
value needs to enter it (§ 4): that binds the vocabulary, not whoever describes a watch. A usage or a disagreement is
attributed to the sources that hold it; what has or has not been read goes into the editorial note. A rule on a figure
says which figure is the value; a precedence says under which value a thing is classed, and does not deny the other.
Only a value whose object is a state of knowledge ('undetermined') speaks of what is known. How values stated on one
subject are read is a reading rule (§ 5), written once, in the comment of the facet. To cite another term of WAO in a
text, its label is written, not its IRI.

## 4. The sorting key for a concept

One preliminary question, then five questions, in order.

0. Does the concept serve to **manage a graph** rather than to describe a watch (a review status, a category of
   event, a type of place)? Yes: outside WAO, without going further.
1. Does the concept **need** a named entity in order to exist (the issuer of a certification, a reference that
   defines it)? Yes: outside WAO. If it only cites one (an inventor), the link does not enter, and one goes on.
2. Is its **preferred** label a **trade name** (the name a maker gave to something it makes, whether or not that
   name is registered), or a collectors' nickname attached to the production of a single house? No: core,
   including eponyms that have become generic (Breguet hands, NATO strap, Côtes de Genève).
3. If so: is it found in the watches of **several independent houses** (a part, a material, an organ of a movement
   supplied to third parties), or does the Berner dictionary give it as a headword? Yes: core, as a named kind of
   a generic value,
   with a 'trade name' annotation and, when a source gives one, a holder given as text.
4. If not: does it designate a **principle of construction** that has no other name (co-axial escapement,
   Tri-synchro regulator)? Yes: core, flagged as such.
5. If not: an appellation specific to one house. Outside WAO, in an extension vocabulary, with a generic parent in
   the core when an attested one exists.

Three further conditions apply to every concept that enters:
- **lexicalisation**: the term is attested in a terminological or technical source that can be cited;
- **uniqueness**: one concept, one place;
- **publishability**: the definition and its source can be distributed under an open licence.

Clarifications:
- question 2 bears on the preferred label: a nickname given as an alternative label does not make an appellation;
- naming a house or a model in the text of a definition is not a dependency. But a definition written from a
  single reference is to be rewritten, and the example moves to `skos:example`;
- a dial or caseback **marking** is generic if it comes from a rule or from a usage common to several houses
  ('T SWISS MADE T'); its variants of typography or of position specific to particular references remain outside
  WAO, under the generic marking. This is a **granularity rule**, not question 1: WAO stops at what is marked (the
  text, the sign); the manner (lettering, position, ink) remains outside WAO. It requires that the generic marking
  exist in the core;
- Wikipedia as the only source is not enough: the source is to be strengthened;
- WAO is bilingual: a definition in one language only is to be completed;
- a **group** counts as a single house: a name used only in the brands of one group is an appellation (Hardlex,
  Lumibrite). Nivachoc is in the core for the opposite reason: a source shows it in a calibre of a house outside
  the group. This count serves the sorting key and the granularity rule: in the derivation types, two companies
  of one group that each designate their calibres are two makers;
- the parent of an appellation is an **attested** concept. When none exists (the 'snowflake' texture,
  'snowflake' hands; for Tapisserie, guilloché, defined by what is seen, can serve as parent), no generic
  concept is invented: the appellation is a top concept of the extension scheme created beside the scheme of WAO.

### The granularity rule: how far the vocabulary goes down

The sorting key (§ 4) says whether a concept belongs to WAO or to a house. The granularity rule says how far WAO
goes down. G1 holds for the parts of the 'Watch parts' thesaurus, G1 bis for the values of the facets, G2 to G4 for
both.

**G1. A part may enter the thesaurus when three conditions are met.**

1. *It has a name.* The term is attested, in both languages or in one with an attested equivalent in the other, by
   an open terminological or technical source: the Berner dictionary first, a standard, a manual, a maker's
   documentation; failing that, by two independent pages of the specialist press that use it for the same thing.
   For the equivalent in the other language, one open source that uses it for the same thing is enough, provided
   it is neither a dealer or an auction house alone, nor Wikipedia alone. When no term was read in the other
   language, the label there is composed ('Labels' says how). A part that can be designated only by a
   circumlocution does not enter. A term that a source cites without defining it or showing what it designates is
   not enough: it must be possible to write the definition from an open source.
   When the attested name is already the label of another concept, the labels are settled before anything is
   created: a label is not shared.
2. *It is generic.* It is found in the watches of several independent houses (a group counts as one house), or the
   Berner dictionary gives it as a headword or as a sub-headword, that is, a term that an entry sets apart under
   its headword and defines. What is found at one house only falls under question 4 of the sorting key, even if the
   Berner dictionary gives it so.
3. *Something is stated of it.* At least one of these needs:
   - a. a facet or a complication is about it ('about part');
   - b. it distinguishes two concepts that WAO already names: one has it, the other does not, and their definitions
     say so;
   - c. it is a constituent part named by the definition or the note of its whole, or of the complication it
     serves. A part that a definition cites only as a neighbour (what another part drives, what it bears against,
     what links it to another) does not enter by this route;
   - d. its presence is a feature that descriptions record: at least two open sources, for the watches of two
     houses, cite it when describing a watch or a calibre, and not when explaining a mechanism (helium escape
     valve, date magnifier, caseback crystal). It is then stated by 'has part of type';
   - e. a reuser has asked for it, with a written and public use case.

   Fixing parts and return parts (screws, pins, cotters, return springs, jumpers) enter only by needs a and b:
   bezel screws enter because the bezel with exposed screws is distinguished by them.

A grouping node places parts under a function without being a part itself ('Control device', 'Complication
mechanisms'). It is exempt from the first condition: its label may be descriptive, and its note says that it
groups. None is created to hold fewer than two parts.

**G1 bis. A value may enter the scheme of a facet when** it has a name and is generic, under conditions 1 and 2 of
G1, and when two things are true. Its broader value in the scheme is correct: everything the value designates, its
broader value designates too; when the correct broader value is missing, it is created first, or one waits. A new
family is checked against the definitions of the existing ones: where a thing falls under two families and has no
value of its own, the case is noted for a later version. A generic value defined by a place ('Crown on the left',
the left-hand side of the case) has as its kinds every value that its definition covers, even one of which usage
does not say it ('Crown at 10 o'clock', usually an additional crown, whereas sources say 'on the left' of the
winding crown), and its note says so. And the facet is able to carry it: under an alternative facet, a value enters
only if a source shows a subject that carries it alone; what is stated only of one indication or of one part of the
watch waits until the facet, or a property stated on the part, allows it.

**Fineness and colour of gold.** These two independent characters are values of one scheme, 'Materials', whose facets
are alternative: they cannot be stated side by side. A value that gives both ('18-carat yellow gold') is therefore a
kind of each, and is not the second concept that G2 excludes. It passes G1 bis by itself: the grid is not completed by
symmetry. The broader value states one character and leaves the other unspecified. Another scheme in which two
independent characters meet is examined before the rule is extended to it.

**G2. Where WAO stops.**

- At the parts and the mechanisms that a dictionary of horology names. The dimensions of a part and the parts
  specific to one calibre do not enter.
- G1 says what may enter, not what must be created. A part that passes G1 is noted for a later version and
  created when the vocabulary has a use for it. A part that a definition names and that does not pass G1 remains
  in the text, as an ordinary word. A new definition does not name a part that passes G1 without that part being
  noted.
- What can already be stated does not receive a second concept (uniqueness, § 4). The whole formed by a part and a
  constituent part that the thesaurus names is stated by the presence of that constituent part: an exhibition
  caseback is a caseback that has a caseback crystal. It has its own concept only if it is the value of a
  facet in which it is opposed to others (hunter case, open-face case).
- A **degree without a threshold** (highly domed, thin, wide) is not a value: it remains an alternative label or a
  text: there is no value 'highly domed crystal' beside 'Domed crystal'.
- A **list that is open by nature** (crown positions, sub-dial layouts) is not completed by symmetry: a value
  enters it when an open source shows, unambiguously, a watch that carries it. One source is enough, because a
  position belongs to no house. A value is refused only on the strength of open sources. The note of the scheme
  states its frame of reference, so that two readers read the same value on the same watch. The frame is the one in
  which the sources give the value, and the note says what is read of a thing that lies exactly between two values.
- Two constructions under one name are not split as long as the sources do not give them two names: the note of
  the concept says what the definition does not cover.
- **Absence** is not read. A generic value means 'with nothing more specified', not 'without the part that its
  kinds add'. What can be stated only by the absence of a value cannot be stated, and the note says so.
- The **manner** remains outside WAO when the thing is in it (rule of markings, § 4): WAO says what is marked, not
  the lettering.

**G3. Facet value and part of the thesaurus.**

- The facet values that are also parts of the thesaurus, under **a single IRI**, are those of the vocabulary in
  its current version: fifty-one concepts in thirteen facet schemes (escapements, energy sources, time bases,
  chronograph couplings and controls…). The list is frozen between two versions.
- A value is added to it, at a change of version, when it adds to its genus constituent parts that the thesaurus
  names (a lever escapement has a pallet fork; a hunter case has a cover; automatic winding has an oscillating
  weight). The addition **is never automatic**: it is decided when the part is created and is announced in the
  release notes.
- A kind created under a value of the list follows it into both schemes: the primary cell and the accumulator,
  under 'Battery or accumulator'; the named shock absorbers and the pare-chute, under 'Shock absorber'; the fixed
  bars and the spring bars, with their quick-release kind, under 'Strap bars'.
- A value that *removes* a part (key winding, monocoque case) remains a plain value.

**G4. Stability.** Creating a concept never changes the meaning of an existing concept. If the creation makes it
necessary to narrow a generic concept (the primary cell and the accumulator under 'Battery or accumulator'), the
generic concept keeps its IRI, its place in its schemes and its use as a criterion; those of its alternative labels
that named only one of the kinds pass to that kind, which is announced in the release notes, and the note of the
kind says where the everyday use of the word goes; the data already written with the generic concept remain true.
The definitions that named the generic concept by the name of one of its kinds are reviewed at the same time. An
existing concept that does not pass the rule is flagged, not withdrawn: a withdrawal
follows § 7.

### Labels

**The English term.** The preferred English label is a term in use for the thing: read in a technical source, on a maker's site
or on two independent pages of the specialist press. The English of the Berner dictionary does not count here, because it is a translation.
To choose between several terms in use: the one that agrees with the labels of the neighbouring concepts, then the headword of the Berner
dictionary, then the most frequent in the sources read. When no term in use is read, it is the headword of the Berner
dictionary or a term that one of its entries sets apart; failing that, the label is composed.
A preferred label that is in use, in English or in French, is not replaced by another that is too, unless one of its words is the label of a
neighbouring concept in another sense.

**Read or composed.** A preferred label is *read* when a source uses the whole of it, or an inflected form, for that thing. It is
*composed* only when no term in use was read in its language and the Berner dictionary has none. A composed label carries an editorial note,
in both languages, that says so and gives the terms read for the thing or its neighbours. Two kinds of composed label need no note:

- a **plain description**: the name of a wider thing or of a part, with a qualifier in its ordinary sense, from which a reader who knows that
  name understands the thing without having met the label ('Date hand', « Cadran plat », « Compteurs à 3 et 9 h »). It gives way when the
  Berner dictionary or a source of the concept has another name for the thing. An image, a proper name, a borrowed word, a word of the trade
  in a special sense, or the word-for-word rendering of a term of the other language is never a plain description;
- the label of a **grouping or of an analytic value of WAO** ('Soft materials', the derivation types).

This concerns the label alone: the concept must still have a name attested in one language (G1). A trade name is kept as it is in both
languages.

**The headword of the Berner dictionary** is one of the English labels when three things are true: the entry defines the concept itself,
not something wider; another English source uses the word for that thing; the word is not a label of another concept, and no text
of WAO uses it for another thing. When two concepts could take it, it goes to the one for which another source uses it.

**Number.** A label is in the singular. It is in the plural:

- (a) when the concept gathers things of different kinds ('External parts'), or names a material by the pieces in which it is supplied
  ('Tritium gas tubes');
- (b) when the term exists only in the plural or names a set as such ('Motion works');
- (c) for the value of a scheme that describes parts carried together (hands, markers, numerals, lugs, bars, pushers, sub-dials), unless it
  describes only one of them. A part that is also such a value keeps the number of its scheme ('Strap bars').

Both languages have the same number, unless the term of one of them requires otherwise ('Small seconds', « Petite seconde »).

**Qualifier in parentheses.** It only tells two homographs apart in one language: it is not an explanation. One exception: the French
« Gilt (procédé de cadran) » keeps the qualifier that the English label needs, although « gilt » has no homograph in French. This holds for
concepts; the label of a collection may explain.

### Local names

The local name of an IRI is made from the English preferred label: lower case and hyphens in the vocabulary, camel case for classes and
properties. It is not in the plural when the label is singular. It may leave out a word, use a usual abbreviation (`18k-gold`), or add the
word that makes it readable alone (`colour-black`). It takes words of the definition when the label is too long or misleads (`reworked`).

The test is a stranger who reads the name without the label: it must not be taken for another thing, nor be false of a thing that the
definition covers. A name that passes the test stays, even if the label has changed. The names of a family have one form.

A name given up is never given to another thing: data already written would change meaning, and nothing would report it. Since `0.1.0`,
no local name changes: another name is another term (§ 7).

## 5. The generic classes and the reading rule

The classes are named by their reading role. An extension graph attaches its own classes to them.

| WAO class | Reading of a facet | What a graph attaches to it, for example |
|---|---|---|
| **Watch configuration** (type) | universal: all the watches of that configuration | a variant |
| **Watch configuration set** (type) | existential: watches made that way exist | a reference that has covered several configurations |
| **Calibre** (type) | universal, with the rule of versions and executions | a calibre |
| **Component design** (type) | universal | a component |
| **Individual watch** (individual) | a fact about an individual | a watch in a sale catalogue |

Whether a reference is a set or a configuration is a **choice of whoever describes**. A set is the correct choice
when one number has designated several configurations, as is common with older watches; it is not reserved for
them. When each reference names a single combination, as in a current brand catalogue, the reference is a
configuration (the 126610LN and the 126610LV are two configurations).

The reading rule is supplemented as follows:
- the calibre follows the rule of versions and executions (one child calibre per execution or per version),
  without which the universal reading would be false;
- the link of a version or of an execution to its original calibre is not a step of lineage: it files a state under
  the calibre of which it is a state. Every other derivation is a step, and a link whose type is not stated is read
  as one. The steps of a version or of an execution are those it carries and those of the calibre of which it is a
  state; a step it carries holds for it and for its own executions only, so that a base calibre on which no step is
  stated remains its own root. The lineage has its reference query, and three checks beside it list the calibres
  whose states have an origin that they do not state, the loops and the links without a type;
- each facet is classed as **alternative** (dial colour, case shape, case material: two values on one subject, neither
  of them a broader value of the other, are an error, except on a configuration set, where they stand for several
  configurations), as **cumulative** (complications, decorations, scales, treatments) or as **mixed** (crown type,
  colour scheme: some values combine and others exclude one another, by a rule that the comment of the facet
  gives);
- a facet that several parts can carry, and whose value would not say on a watch which part is concerned (colour,
  material, surface finish, decoration or treatment), is stated on the component. On a watch, a shortcut named
  after the part states it, for the parts that have one ('dial colour', 'case material', 'dial finish'). A
  property that several parts can carry and that is stated directly on a watch says in its comment how it is read
  there: 'luminescent material' is that of all the luminous parts; 'print colour', 'printed text' and 'scale' do
  not say which part carries the value; the base, the highest value, the unit and the graduation mode are those
  of the only scale; 'decoration process' is that of the decoration of the dial. A character with no shortcut is
  stated through the link to the component: that all the watches of a configuration have a green bezel insert is
  stated by 'always has component', towards an insert whose colour is green;
- on a configuration, everything holds for all its watches, except 'has component' and the dated fitment, which say
  only that some are so equipped: a bracelet offered as a choice, a calibre that not all of them are known to
  carry. 'Powered by' and 'always has component' are thus universal, like the facets; the second describes the
  watch as delivered. On a configuration set, each of these links is existential, and 'always has component' is
  not expected. 'Always has component' is a sub-property of 'has component': a query for the components of a
  watch reads both, unless it applies the sub-properties. Stated gaps: that every movement of a calibre has a
  given component; that every watch has one or the other of two components; that a watch has two parts of one
  design; that a part of the movement other than its frame is openworked (an oscillating weight, a barrel); the text
  of an engraving that all the watches of a type carry, on a caseback for instance; that a movement is shaped, when its
  outline is not given;
  the marks struck on a bracelet or a clasp; whose mark a maker's mark is, or which office applied a hallmark, unless an
  extension vocabulary has a value for it; the figure of a fineness that no material gives (platinum of 950 thousandths);
- on a configuration set, two values do not say that one watch has both, whether they belong to one facet, to two
  facets, or to a facet and a measurement: each says only that watches made that way exist. Values that go together
  are stated on a configuration or on a component;
- each facet states its reading (alternative, cumulative or mixed) by `wao:facetReading`; the inheritance of a
  version or of an execution has its reference query, and the measurements of a calibre are inherited like its
  facets;
- the values of a mixed facet that exclude one another are given by `wao:exclusiveValues`, which ties the facet to
  collections of values. A value counts as the nearest member of the collection, itself or a broader value; two values
  that count as two different members contradict each other, unless one of the two values is a broader value of the
  other. A pair in no collection is not declared exclusive;
- which source is enough to establish a fact is a rule of evidence: it is not in WAO.

The rule can be expressed neither in RDFS nor in OWL. It is given in the definition of each class and in the
comment of each property; the reference queries apply it, and the SHACL shapes of
`shapes/wao-shapes.ttl` check the part of it that data can contradict.

### The reading of a measurement

A **measurement** is a property with a numeric value that states its unit by `wao:measurementUnit`, with a UCUM
code: `mm`, `m`, `h`, `Hz`, `/h` (a number per hour) or `1` (a count). There are sixteen of them. The two numbers
of a scale (`scaleBase`, `scaleHighestValue`) are not measurements: their unit is proper to the scale. They follow
the rule of the literal and that of the single value; they have neither a stated unit nor a nominal value.

| WAO class | Reading of a measurement |
|---|---|
| **Watch configuration** | a single value: the nominal value common to its watches |
| **Watch configuration set** | existential: several values state that the set covers configurations that differ in that measurement |
| **Calibre** | a single value, which its versions and its executions take from it, like an alternative facet |
| **Component design** | a single value: the nominal value of the design |
| **Individual watch** | a single value: the one given for that watch |

1. **Nominal value.** On a type, the value is the one its maker sets for it, published or not. A dimension measured
   on a watch is a fact about that watch: it may be evidence of the value of its type, it is not that value. Which
   source is enough to establish the value of a type is a rule of evidence: it is not in WAO. On an individual watch,
   the value is the one given for that watch, the nominal value of its configuration or a dimension
   measured on it: the two are mixed under one property, with nothing in this version to mark which of them a value
   is, and saying which is also a matter of evidence. When the watch is linked to no configuration (it is linked to a
   configuration set only, or to no type), there is no nominal value of a configuration: the value is simply the one
   given for that watch, measured on it or not. The Berner dictionary names the pair: nominal dimension, on the
   drawing; actual dimension, measured on the part (Berner, entry 868).
2. **A single value.** Two different values of one measurement on one subject are an error, except on a
   configuration set, where they state that the set covers configurations that differ in that measurement.
   Values are compared as numbers: `42` and `42.0` are the same value, and so are `28800` and `28800.0`.
3. **Inheritance.** On a calibre, a measurement is read like an alternative facet. It holds for every movement of
   the calibre, those of its versions and executions included, and a child calibre takes it from its original
   calibre without having to restate it. What changes from one version or execution to another (a jewel count, a
   frequency, a power reserve) is stated on each child calibre, not on the original calibre. A value of the child
   calibre that differs from that of the original calibre contradicts the rule: either the original calibre says
   too much, or the link is not that of a version or an execution. Outside the calibre, a measurement is inherited
   from nothing: neither from a set to a configuration, nor from a type to an individual watch, nor from a
   component to the watch that carries it.
4. **Literal.** A strictly positive number; only a count may be zero. Under a property whose range is
   `xsd:decimal`, an `xsd:decimal` or `xsd:integer` literal: every integer is a decimal, and
   `rdfs:range xsd:decimal` remains correct. Under a property whose range is `xsd:integer`, an `xsd:integer`
   literal. Neither `xsd:float`, nor `xsd:double`, nor a character string. A type derived from the integer
   (`xsd:int`, `xsd:long`, `xsd:nonNegativeInteger`…) denotes the same value: it is a spelling to be brought back
   to `xsd:integer`, a warning and not an error. In SHACL, `sh:datatype xsd:decimal` alone would reject the
   integer: the shapes test the datatype and the form in a query. In JSON-LD, a JSON number with a fractional
   part takes the form of an `xsd:double` (`39.5` becomes `3.95E1`), whatever the type of its term, and that form is
   rejected here: a measurement is written there as a string (`"39.5"`), under a term that the context
   (`ontology/context.jsonld`) types as `xsd:decimal` or `xsd:integer`.
5. **Unit and conversion.** The value is written in the stated unit. When the source gives the measurement in
   that unit, that value is the one retained, even if the source also gives it in another. A dimension given in
   English inches is converted at 25.4 mm per inch (Berner, entry 2707), with no more digits than the source
   warrants. A size in lignes is not converted: it is a class of size, given to the quarter of a ligne (Berner,
   entry 2002), and not a dimension; a calibre of 11 ½ lignes is stated at 25.60 mm, whereas 11 ½ lignes make
   25.94 mm. Given alone, it leaves the measurement unstated. Water resistance is converted at 10 m for 1 bar or
   for 1 atmosphere (watchmaking convention, Berner, entries 306 and 249); a power reserve, at 24 h for one day.
   A water resistance given in feet or in fathoms is not converted: the equivalents in use are rounded (330 ft for
   100 m, Berner, entries 249 and 306). Given alone, it leaves the measurement unstated.
6. **Approximation, tolerance, range.** Of a value given as approximate, the number is written; of a dimension
   given with its tolerance, the nominal value; when the source distinguishes a typical value and a bound, the
   typical value; a single figure given as a minimum or as a maximum is written as it is. A range with neither a
   nominal nor a typical value is not written as two values: the measurement remains unstated.
7. **Two expressions of the frequency.** On one calibre, inherited values included, the vibrations per hour are
   exactly 7,200 times the frequency in hertz. The code `/h` does not say so: it counts vibrations, that is,
   half-oscillations. A frequency in hertz that does not come out exact is not given rounded beside the
   vibrations: only the vibrations are then given. A quartz resonator or a tuning fork receives the frequency in
   hertz only.
8. **Size of a case that is not round.** The diameter is the single figure by which the size is expressed, whatever
   the direction in which it is taken; the width (from 9 to 3 o'clock, without the crown), the length and the
   lug-to-lug length (from 12 to 6 o'clock) are dimensions. The diameter and the dimensions may stand together, each
   for what it is, and the diameter may have the value of one of them. Two figures give no diameter. Sources call
   'length' now the length with the lugs, now the length without them, and most do not say which: the length from lug
   tip to lug tip is the lug-to-lug length, whatever the source calls it; any other stated length is the case length,
   which does not say whether the lugs are included.

The shapes check these rules on data: datatype and form of the literal, positive value, single value, inherited values
included, agreement of the frequencies, vibrations without a mechanical oscillator; as warnings, the datatype to be
normalised and the measurement on a class where it is not expected.

Stated gaps, with no property in this version: whether the length of a case includes the lugs, when it is not
given as the lug-to-lug length; the size of a calibre in lignes; a range with neither a nominal nor a typical
value; a water resistance given in feet or in fathoms only; the mark of an approximate, converted or measured value.

Levels absent from this version: the movement of an individual watch (its number, the 'married' watch), the
physical part of an individual watch, the ébauche.

### The reading of a period

Only the dated fitment has a period. Its start is given by `schema:startDate`, its end by `schema:endDate`. A bound that falls between two dates,
or on one side of a date, is not given: it is limited, by `wao:startNotBefore`, `wao:startNotAfter`, `wao:endNotBefore` and `wao:endNotAfter`.

1. **Form.** A year, a month or a day, as a text (`xsd:string`) in the form of ISO 8601: `"1990"`, `"1990-06"`, `"1990-06-15"`. Not `xsd:gYear`,
   `xsd:gYearMonth` nor `xsd:date`: standard SPARQL orders none of the three, even two values of one type, and for most engines none of them is
   equal to the text. `STR()` gives the text of all of them: a query that uses it also reads data that are not normalised.
2. **Bounds.** The period is that in which the watches so equipped were made. Both bounds belong to it. A year alone says that the bound falls in
   that year, without saying when. The period says nothing of the time outside it: that watches were so equipped from 1960 does not deny that
   others were in 1959.
3. **Comparison.** Two dates are compared at the precision of the less precise one: both are cut to the length of the shorter, then compared as
   texts. June 1990 is thus neither before nor after 1990. That does not make them equal: January and June 1990 are each neither before nor after
   1990, and one is before the other. The rule compares two dates; it neither sorts nor groups a list.
4. **A date in a period.** A period contains a date when they have at least one day in common: a period from June to August 1970 contains 1970. It
   does so for certain when the start is before the date or falls within it, and the end is after the date or falls within it. The start is read
   from `schema:startDate` or `wao:startNotAfter`, the end from `schema:endDate` or `wao:endNotBefore`; when both are stated, either is enough. A
   period from 1989 to 1995 contains June 1990. A period from 1990 to 1995 does not say so: its start may be later in 1990. The answer is then 'not
   stated', never 'no'; it is also 'not stated' when the start or the end has neither date. On data that the shapes accept, this test gives no
   wrong 'yes', but it misses some certain cases: a period that starts not before 1970 and ends not after 1970 is wholly in 1970.
5. **One start and one end** at most, the start not after the end. An absent bound says nothing: a start alone does not say that the watches are
   still so equipped. Equipment dropped, then taken up again, has two dated fitments.
6. **Limits.** A limit has the form of a bound, and one value at most. `"1965"` means 'not before the beginning of 1965', or 'not after the end of
   1965'. Limits may stand beside the bound that they limit, but do not contradict it, nor each other. They say nothing of the time outside the
   period.

| The source says | Stated |
|---|---|
| 'introduced in 1965 or 1966', 'introduced in 1965/66' | `wao:startNotBefore "1965"`, `wao:startNotAfter "1966"` |
| 'introduced in the 1960s', 'from the late 1960s' | `wao:startNotBefore "1960"`, `wao:startNotAfter "1969"`: the wording gives the decade, not the years within it |
| 'until the early 1970s' | `wao:endNotBefore "1970"`, `wao:endNotAfter "1979"` |
| 'fitted in the 1960s', with nothing on the start or the end | `wao:startNotBefore "1960"`, `wao:endNotAfter "1969"`: not a start in 1960 and an end in 1969 |
| 'fitted from 1965 to 1966' | the bounds: `schema:startDate "1965"`, `schema:endDate "1966"` |
| 'by 1968', 'from at least 1968', 'earliest known example 1968' | `wao:startNotAfter "1968"`: the start is **not after** 1968 |
| 'until at least 1977', 'latest known example 1977' | `wao:endNotBefore "1977"`: the end is **not before** 1977 |
| 'introduced after 1975' | `wao:startNotBefore "1975"`: the year itself, which the source may include |
| 'pre-1964', of a part no longer fitted afterwards | `wao:endNotAfter "1964"`, for the same reason |
| 'introduced in mid-1961' | the year, as a bound: `schema:startDate "1961"` |
| 'introduced in the second quarter of 1960' | `wao:startNotBefore "1960-04"`, `wao:startNotAfter "1960-06"` |
| 'about 1965', 'c. 1965', 'circa 1960s' | nothing: the word gives no margin. Do not write 1964 and 1966, nor 1960 and 1969 |
| 'transitional' | nothing: the word names a kind of dial or of case, not a date |
| 'in the 1968 catalogue', 'shown in 1969' | nothing by itself: the date is that of the offer, not of the making |

The shapes check the form, the single value, the order and the agreement of the limits; as warnings, the datatype to be normalised and
the address `http://schema.org/` in place of `https://schema.org/`.

Stated gap: an approximate date ('about 1965', 'circa 1960s'). Such a bound remains unstated: unlike an approximate measurement, `"1965"` would say that the
bound falls in that year. Also without a property in this version: the period of production of a
configuration, of a set or of a calibre; the year in which an individual watch was made; the date of an intervention; the date of a derivation.

## 6. What enters, module by module

### Core
- **'Watch parts' thesaurus** (216 concepts, ISO 25964).
- **Anatomical facets** and their properties, for the external parts and for the movement.
- **Cross-cutting schemes**: materials, complications, colours, colour schemes, shapes.
- **Named kinds in general use**: Incabloc, KIF, Novodiac, Etachoc, Etachron regulator system, Diashock,
  Parashock, Nivachoc, Magic Lever, Nivarox, Nivaflex, Nivachron, Glucydur, Elinvar, LumiNova, Super-LumiNova,
  Zaratsu polishing. Those known by the name their maker gave them carry a 'trade name' annotation and, when a
  source gives one, a holder given as text.
- **Measurements**: dimensions of the movement and of the case, frequency, jewels, power reserve, water
  resistance, strap attachment width.
- **Structure**: 'Component design', 'part type', 'has component', 'always has component', 'about part', 'has
  complication', 'powered by', and the type-level **dated fitment** (which component or calibre equips a type of
  watch and, when it is stated, over which period).
- **Derivation types** of a calibre, all eight: 'Execution of a calibre' and 'Version of a calibre', which the
  reading rule requires, and the six generic types ('Modification of a calibre', 'In-house evolution', 'Supplied
  movement under the brand's own number', 'Ébauche finished by the brand', 'Clone by another maker', 'Unbranded
  version sold to other brands'). Facts of derivation between named calibres remain outside WAO; so do the names
  of the company that designates a calibre and of the one that produces it, which may be two.
- **Anchor points**: the 'certification' property and its two generic top concepts ('Chronometer certifications',
  'Quality and origin labels'), without any issuing body.
- **Reading rules**: those of § 5, written in the definition of each class and in the comment of each property.

### Taxonomy
Formats (the way the watch is worn), displays, uses and styles. Three clarifications:
- the 'Spaceflight' use is defined by qualification, not by the fact of having been worn;
- the smartwatch has its place among the formats, as a kind of wristwatch, although it differs from the wristwatch
  by its technology and not by the way it is worn; WAO has its format, not its anatomy (§ 1);
- a display is not a complication: each has only one place.

### Appellations specific to one house (outside WAO)
Parachrom, Chromalight, Microstella, Triplock, Twinlock, Chronergy, Paraflex, Oystersteel and the five bracelets
(Rolex); Hardlex, Lumibrite, Spron (Seiko); Gyromax (Patek Philippe); Hesalite (Omega); Tapisserie and its sizes
(Audemars Piguet); the 'snowflake' texture (Grand Seiko); 'snowflake' hands (Tudor); Pellaton winding
(IWC); 'Broad Arrow' hands (Omega). The core provides a generic parent when an attested one exists.

### Individual watch (experimental)
The fitted part, and three questions asked of it, each with its property and its scheme: where the part comes from
(originality statuses), what was done to it after it was made (intervention statuses), what time and use have done
to it (conditions). An answer to one says nothing of the others: a relumed dial is not thereby original, and an
original one is not thereby untouched. 'Untouched' is a value because collectors say it of a part: it is not read
from the absence of an intervention (§ 4, G2). Stated gaps: a part known not to be the original one, without its
being known which kind of replacement it is; a genuine part of the right period that is not correct for the model;
that one kind of intervention only is ruled out or in doubt (a case said to be unpolished); whether a cleaning is
an intervention; who carried out an intervention. The module was tried on parts described in the specialist press,
not yet on a dataset, hence the word 'experimental' and the status `unstable` of its terms (§ 7).

## 7. Versions

**One version for the whole.** The classes and properties, the three vocabularies and the shapes are published together, under one number. Each file declares
it at its head (`owl:Ontology`, `owl:versionInfo`), and each term points to its file (`rdfs:isDefinedBy`). The JSON-LD context and the reference queries follow
the same number; the queries have no address, they come with the release.
The examples come with the release too: a new one raises `MINOR`, a correction to one raises `PATCH`. No data depend on them.

| File | Address | Imports |
|---|---|---|
| `wao.ttl` | `https://w3id.org/wao/ont` | nothing |
| `vocab-core.ttl` | `https://w3id.org/wao/core` | `ont` |
| `vocab-taxonomy.ttl` | `https://w3id.org/wao/taxonomy` | `core` |
| `vocab-individual.ttl` | `https://w3id.org/wao/individual` | `core` |
| `wao-shapes.ttl` | `https://w3id.org/wao/shapes` | nothing |

`https://w3id.org/wao/` is the address of the whole: an ontology that holds nothing but the import of `taxonomy` and `individual`, which bring the others. It is
written from the files above at each publication, with their number, licence and date. The shapes stay apart.

`wao.ttl` cites concepts of the vocabulary without importing it: they are values of annotations, which need no declaration, and an import would make a circle.

**The number** has three parts, `MAJOR.MINOR.PATCH`, and says what becomes of data already written. One part is raised by one, and those after it go back to `0`:

| Part | Raised when | Examples |
|---|---|---|
| `MAJOR` | incompatible change: data that followed the rules may have to be corrected, or no longer mean the same | a term withdrawn; a meaning narrowed; a value taken out of a facet; a broader value removed; a reading rule added or made stricter (a new exclusion, a cumulative facet that becomes mixed or alternative) |
| `MINOR` | something new, compatible: data that followed the rules still do, but more can be said, found or reported | a new term; a value added to a facet; a broader value added, if no new exclusion follows; a rule relaxed; a label that passes to another concept; a term deprecated; a shape that reports what a rule already forbade; a new warning |
| `PATCH` | correction: nothing changes in what the data say, nor in what a query or a shape finds | a spelling, a note, a source, a clearer wording, a status other than `archaic` |

A definition is narrowed when something it covered is no longer covered. The rule admits no exception: it holds below `1.0.0`, and for the
experimental module. An address given up is never used again.

**A draft and a published version.** A number that ends in `-draft` is a working state: the content still changes, and there is no version address. What is
published has a number without it, `0.1.0` included, and never changes: it has a date (`dcterms:issued`) and an address of its own for each file
(`owl:versionIRI`), such as `https://w3id.org/wao/1.0.0/core`. A published version imports the files of its own number; a draft imports the current ones.

**Withdrawal.** A term is first deprecated, which raises `MINOR`: it keeps its entry and its labels, with `owl:deprecated` and the term that replaces it when there is
one (`dcterms:isReplacedBy`). It is withdrawn at the earliest when `MAJOR` is next raised: it then leaves its schemes and its facets, and
its address still says what replaces it, for its entry keeps its type and its labels. It is never used again for another thing.

**The status of a term.** Every class, property, concept, scheme and collection carries one status (`vs:term_status`), one of the four strings below. It says how far
the meaning is settled. It does not speak of the labels, of a source that is missing, nor of what WAO lacks. Every term may be used, but the `archaic` ones.

| Status | Meaning |
|---|---|
| `unstable` | The meaning is expected to change. Either the term belongs to the experimental module, or a question is recorded whose answer would merge the term with another, split it, or widen or narrow what it covers; its `skos:editorialNote` then gives the question, in both languages, after 'Open question:' |
| `testing` | Checked against the sources it cites, when it cites some. No such question is recorded, and no specialist has reviewed the term |
| `stable` | Reviewed by a watchmaker and, for a class or a property, by an ontology specialist too, who found the meaning right and left no question open. We do not intend to change it |
| `archaic` | Deprecated (`owl:deprecated`), whatever its status was: not to be used in new data |

No term is `stable` yet: no term has been reviewed by a watchmaker. The terms of the experimental module are those that `vocab-individual.ttl` declares and those that `modules.tsv`
gives to `individual`. 'Individual watch' and 'fitted component', which the core uses without it, are not among them.

A question counts for each term whose own meaning the answer would change: both terms of a possible merger, but not the terms narrower than they are. The status of a scheme is that of
what its note admits, the status of a collection that of the grouping it makes: neither speaks of the concepts they hold, and a value added to a scheme does not change it.
Once the question is settled, it leaves the note and the term is `testing` again. A `stable` term whose meaning changes is `testing` again, and one on which a question opens is `unstable`.

Elsewhere 'unstable' often warns of a change without notice. Here it loosens no rule on the number: a meaning narrowed raises `MAJOR`, and a meaning widened `MINOR`, whatever the status. A
change of status raises `PATCH`, except a deprecation, which raises `MINOR`. The heads of the files, the shapes and the reference queries have no status: the number speaks for them.

**Release notes** come with each version. They name the terms created, deprecated and withdrawn, the values added to a facet or taken out of it, the broader values
changed, the labels that pass to another concept, the statuses changed and the reading rules changed.
