# Release notes

What each part of a version number means is said in `docs/scope.md`, section 7. The files of a published version never change:
`https://w3id.org/wao/0.1.0/core` always gives the core of version 0.1.0.

## 0.4.0 (2027-01-02)

- **Eight new concepts**: the materials `polycarbonate`, `cellulose-acetate`, `polyacetal`, `21k-gold` and `22k-gold`; the parts `stepping-motor-rotor` and `generator-rotor`, the second being the one that an electronic
  circuit brakes in a Spring Drive; and a reverser type, `roller-reverser`, that of the Gyromatic.
- **Three meanings widened**: `end-link` (also of a rubber or other soft strap), `vertical-clutch` (also one that stands beside the chronograph seconds wheel, and with or without a brake) and `reverser-wheels` (the
  shape of the teeth is no longer part of the definition). No data to convert.
- **Sources**: 50 terms have one or more further sources. The dates of Nivarox are given with their sources. 'wig-wag reverser', read nowhere, is no longer
  displayed as a name in use.
- **Texts corrected, same meaning**: `colour-orange` (that orange is legible under water is now attributed, and its contradiction given), `quick-release-spring-bars` (their date leaves the definition for a note), and the
  examples of `calibre-evolution`, `flat-caseback` and `lugToLugLengthMm`.
- **Nivachoc**: the holder of the trade name is now given, Nivarox-FAR (Swatch Group), from the Swiss trade mark register. No data to convert.
- **The addresses answer**: `https://w3id.org/wao/` and the address of every term, since 1 January 2027, for the published versions too.
- **Contributions**: `CONTRIBUTING.md` says how to propose a correction or a text, and on which terms.
- **Status of the terms** (`docs/scope.md`, section 7): what `unstable`, `testing`, `stable` and `archaic` mean here. The terms of the individual watch module are now `unstable`, as are
  the 25 concepts below, on whose meaning a question is open: the editorial note of each gives the question. The others are `testing`. 57 schemes had no status; they have one. No term has
  been reviewed by a watchmaker, so none is `stable`. No meaning changes: no data to convert.
- **Concepts with an open question**: `14k-gold`, `14k-pink-gold`, `14k-white-gold`, `14k-yellow-gold`, `18k-pink-gold`, `adjustable-mass-balance`, `alpha-hands`, `arrow-markers`, `box-crystal`, `calibre-clone`, `calibre-modification`, `calibre-version`, `cheve-crystal`, `cotes-de-geneve`, `exposed-screw-bezel`, `faceted-crown`, `flat-dial`, `flat-lugs`, `lance-hands`, `louis-xv-hands`, `pink-gold`, `sliding-pinion-reverser`, `supplied-movement`, `swivel-clasp`, `triangle-markers`.

## 0.3.0 (2026-12-31)

- **Limits of a period**: four properties, `startNotBefore`, `startNotAfter`, `endNotBefore` and `endNotAfter`, for a dated fitment whose start or end falls
  between two dates or on one side of a date: 'in 1965 or 1966', 'in the 1960s', 'until at least 1977'. 'About 1965' still has no property.
- **Reading rules** (`docs/scope.md`, section 5, the reading of a period): rule 6, on the limits, is new; rule 4 reads the start from `startNotAfter` too, and the
  end from `endNotBefore`. A decade, which the notes of 0.1.0 said to leave out, can now be stated.
- **Shapes**: they read these four dates, and a new one, `wsh:PeriodLimits`, reports those that contradict each other, or the start or the end stated beside them. Data that do not use them get the same results.
- **Examples**: a twenty-second question, which parts are known to have been fitted in a given year, and four cases of limits among the reading rules.

## 0.2.0 (2026-12-29)

- **Examples** (`examples/`): twenty-one questions that people ask about watches, each with its answer, on a small dataset of invented watches; the questions that
  WAO cannot answer; and the main reading rules, with cases that follow them and cases that do not.
- **Barrel**: the definition no longer leaves out the plain barrel, without teeth, of a watch with a fusee.
- **The rule of version numbers holds from 0.1.0 on.** An incompatible change raises `MAJOR`, a compatible addition `MINOR`, a correction `PATCH`. This replaces the
  sentence of the notes of 0.1.0 according to which nothing was promised below `1.0.0`.

## 0.1.0 (2026-12-29)

First public version. Everything in it is new.

**What it holds**

- 763 concepts in 64 schemes, in English and French, each with a definition and its sources: 214 watch parts, and the materials, complications,
  facet values, formats, displays, uses and styles.
- 8 classes, 110 properties to describe a watch, a calibre or a component, 16 of them measurements, and 9 annotations that say how they are read.
- 21 SHACL shapes, which check a dataset against the reading rules.
- Six reference queries and a JSON-LD context.

**What to know before relying on it**

- **No term has been reviewed by a watchmaker.** The vocabulary was compiled from the sources cited with each concept, then
  cross-checked against them. Every term
  has the status `testing`.
- Below `1.0.0` nothing is promised from one version to the next, except that an address given up is never used again.
- The individual watch module is experimental: it has not been tried on a dataset.
- The shapes do not report a property or a class that WAO does not have: check the spelling of your terms. Beyond two links of inheritance between calibres,
  they may miss a contradiction or, in one case, report one that is not there (see the head of the file).
- An approximate date ("about 1965", "the late 1960s") cannot be stated in a dated fitment: leave the bound out. `docs/scope.md`, section 5, lists
  the other known gaps.
- Whether a later state of a calibre, under the same number, that differs only by a surface treatment or by its finishing is a version of it is not settled.
- The queries and the shapes have been run with rdflib and pyshacl only.
- There is no example dataset yet.
