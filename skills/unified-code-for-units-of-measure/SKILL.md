---
name: unified-code-for-units-of-measure
description: Use when asked to write, parse, validate, compare, or convert units of measure as UCUM (Unified Code for Units of Measure) strings for machine exchange, such as the unit of a lab result in FHIR, HL7 v2, or LOINC data, or to review software that handles UCUM. Covers the case-sensitive ASCII grammar, prefixes and atoms, annotations, special and arbitrary units, and conformance levels. Distinct from [[loinc-clinical-coding]], which names the test and works with UCUM for its units, and from [[data-quality]], which covers data fitness generally.
---

# Unified Code for Units of Measure (UCUM)

UCUM is a code system for units of measure, intended to cover the units used in international science, engineering, and business. Its purpose is unambiguous electronic communication of quantities with their units. It is aimed at machines, not at print or display: a UCUM string is for a message, and a screen can show a friendlier form. It was developed by Gunther Schadow and Clement J. McDonald, is maintained by the Regenstrief Institute and the UCUM Organization, and is inspired by and heavily based on ISO 2955-1983, ANSI X3.50-1986, and HL7's "ISO+" extensions. The specification is at <https://ucum.org/ucum>, and the version consulted for this skill is 2.2.

UCUM does not need a table of every valid unit. Its tables of terminal symbols (prefixes and unit atoms) are fixed for each revision, and any expression built from those symbols with the grammar is a valid code with precisely defined meaning.

## Input required

- The quantity and its current unit text, for example `mg/dL`, `10^3/uL`, `mmHg`, or a free-text unit from a local system.
- The kind of quantity (mass concentration, count, pressure, rate, and so on), so the unit can be checked against it.
- The target: a FHIR `Quantity`, an HL7 v2 field, a database column, or a conversion.
- Whether conversion is needed, and between which units.
- Whether the unit is a measured physical quantity, a count, or an assay-specific unit.

## Questions to ask first

1. What is the quantity (and the LOINC code, if there is one) and what unit text do you have?
2. Where will the unit be used, and does that format require UCUM?
3. Do you need to validate, normalise, compare, or convert?
4. Is the unit physical (proper), on a non-ratio scale such as temperature or pH, or assay-defined (arbitrary)?
5. Does your software need full or limited UCUM conformance?

## Concepts

### Lexical rules

- Expressions use only 7-bit US-ASCII. A unit symbol may use characters 33 to 126, except double quote, parentheses, plus, minus, period, solidus, equals, square brackets, and curly braces, which have special meaning. A symbol is never only digits, because a digit string is an integer.
- Symbols are **case sensitive** by default. `mg` is milligram; `Mg` is not. For each symbol there is also a case-insensitive variant, for systems that cannot preserve case, but the two forms are incompatible, and mixed case in the insensitive form has no meaning. Prefer the case-sensitive form.
- Whitespace is not recognised inside a unit term and should not occur. An implementation may flag it as an error.
- **Prefixes.** A metric atom may take a prefix, joined with no separator. The prefix is the longest leading substring that matches a valid prefix where the remainder is a valid metric atom. An atom that already carries a prefix cannot take another. In particular, micro is `u` (not the Greek mu), so microlitre is `uL`.
- **Square brackets** are part of an atom's symbol, in matched, unnested pairs. Atoms like `[iU]` (international unit), `[pH]`, `[degF]`, and `[lb_av]` are written with them, and the brackets are fixed in the tables. Millimetre of mercury is `mm[Hg]`: the prefix `m` on the atom `m[Hg]` (meter of mercury column). Take atoms from the symbol table rather than composing them by hand.
- **Curly braces** hold annotations. They are for human context and have no meaning in the semantics: `{RBC}` is equivalent to `1`, and `%{vol}` to `%`. Annotations must not be nested, they end a symbol, and a parser with full conformance discards them. Do not put anything that affects meaning in an annotation.

### Syntax

- **Multiplication** is the period `.` and is mandatory; a space is not a multiplication sign. **Division** is the solidus `/`, as a binary operator, or as a leading unary that inverts the unit that follows it (`/min`).
- Terms are evaluated strictly **left to right**, with period and solidus at the same precedence. So `a/b.c` means (a/b) times c, not a/(b times c). Use parentheses to be explicit: `a/(b.c)`.
- **Exponents** are integers written directly after the unit, with a minus sign for negatives and an optional plus sign for positives: `m2`, `s-1`. The exponent applies to the prefix and the atom together, so `cm3` is 10^-6 m3.
- **Integers** can stand in for a simple unit, but a digit string followed by an atom character is a symbol: `123` is a number and `12a` is a symbol. Because the period is only multiplication, `2.5` means 2 times 5.
- **Powers of ten** use the atom `10*` (the spec's table also lists `10^` as a second symbol for the same number). A blood count of 10 to the 3 per microlitre is written `10*3/uL`.
- Parentheses nest terms and cannot be preceded by a prefix, and an exponent can no longer follow a closing parenthesis.

### Special units and arbitrary units

- **Special units** are on scales that are not ratio scales, such as the degree Celsius, degree Fahrenheit (`[degF]`), and pH (`[pH]`). They cannot take part in ordinary unit algebra the way proper units do, and conversion goes through a defined function. Do not multiply, divide, or exponentiate them as though they were proper units.
- **Arbitrary units** depend entirely on the assay procedure. They are marked in the tables with a bullet, have no dimension, and cannot be converted to or compared with any other arbitrary unit. `[IU]` and `[iU]` are arbitrary. Any term containing an arbitrary unit is itself arbitrary. Two results in international units from different assays are not interchangeable unless the assay says so.

### Conformance

- **Full conformance** compares unit expressions by meaning, so it detects that two different strings are equivalent, for example `mg/dL` and `g/L` scaled appropriately, or a unit with and without an annotation.
- **Limited conformance** may compare strings literally and need not detect equivalence. A limited system can still send valid UCUM, and often holds a fixed table of unit strings with fixed conversion factors.
- Say which level you are implementing, and do not claim full conformance for string comparison.

## Common clinical units

These are well-formed, but confirm each against the UCUM tables before use.

| Quantity | UCUM string |
| --- | --- |
| Glucose, mass concentration | `mg/dL` |
| Substance concentration | `mmol/L` |
| Blood cell count, thousand per microlitre | `10*3/uL` |
| Blood pressure | `mm[Hg]` |
| Heart rate | `/min` |
| Body temperature | `Cel` or `[degF]` |
| Percentage | `%` |
| Acidity | `[pH]` |
| Body weight | `kg` |
| Body height | `cm` |
| Enzyme activity | `U/L` |
| International units per litre | `[iU]/L` |

## Use with FHIR, HL7 v2, and LOINC

- **FHIR.** A `Quantity` has `value`, a human-readable `unit`, `system` set to `http://unitsofmeasure.org`, and `code` set to the UCUM string. The human unit text can differ from the code; the code is what machines compare.
- **HL7 v2.** Units appear in a coded element, with the UCUM string as the identifier and the coding system declared.
- **LOINC.** LOINC records example units as UCUM, and the unit has to fit the code's property. Converting a mass concentration result to molar units changes the quantity and may need a different LOINC code. See [[loinc-clinical-coding]].

## Method

1. **Identify the quantity.** Decide whether it is a proper physical quantity, a count, a special-scale value, or an assay-defined quantity.
2. **Map the unit text to a UCUM string.** Start from the symbol table, not from memory. Use `u` for micro, put atoms with brackets in brackets, and write `10*n` for powers of ten.
3. **Write operators strictly.** Use periods for multiplication and a solidus for division. Add parentheses wherever a denominator has more than one factor.
4. **Add annotations sparingly.** Put context such as `{RBC}` in curly braces, and only when it helps a reader. Never rely on it for meaning.
5. **Validate.** Check the character set, case, balanced brackets and braces, no whitespace, no prefix on a prefixed atom, and every symbol in the tables for the revision in use. Do not use a format check as proof of validity.
6. **Check dimension.** Confirm the unit matches the property of the observation, such as mass concentration versus substance concentration.
7. **Convert only where defined.** Convert proper units by their definitions; convert special units through their functions; refuse to convert arbitrary units across assays. Molar and mass conversions need the molecular weight and so are not pure unit conversions.
8. **Carry the original.** Store the unit as sent beside the normalised UCUM string, and keep the display text separate from the code.

## Output format

1. The UCUM string, its kind (proper, special, or arbitrary), and the spec revision used.
2. How the string was built: prefix, atom, exponent, and operators.
3. Any conversion, with the factor and the assumption behind it.
4. A snippet for the target format, for example a FHIR `Quantity`.
5. Warnings and open questions, such as a unit that cannot be confirmed in the tables.

## Ground rules

- Never invent a UCUM symbol or prefix. If it cannot be confirmed in the tables, say that it is unverified.
- UCUM is case sensitive; do not change case to make a string look right.
- Do not treat an annotation as meaningful, and do not compare units by their annotations.
- Do not apply algebra to special units or compare arbitrary units across assays.
- Use UCUM for machine exchange. Use human display units for people.
- A wrong unit in a clinical result is a patient-safety risk; conversions that affect interpretation need qualified review.
- Respect the UCUM license, available at <https://unitsofmeasure.org/license>.

## Self-check before answering

- Is every symbol in the tables, in the right case, with no whitespace?
- Is the evaluation order what I meant, with parentheses where a denominator has several factors?
- Did I use `u` for micro and the exact atom for powers of ten?
- Did I treat special and arbitrary units correctly?
- Does the unit match the quantity's property?

## Common pitfalls

- Writing the Greek mu or `µ` instead of `u`.
- Changing case, such as `ML` or `Ml` for `mL`.
- Writing `/` with several factors after it and expecting multiplication to bind first.
- Omitting the period, or using a space or an asterisk as the multiplication sign.
- Adding `^` for exponents, such as `m^2`, instead of `m2`.
- Treating `2.5` as a decimal number; in UCUM it is 2 times 5.
- Putting meaning in annotations, such as `mg{as_creatinine}`, and expecting systems to distinguish it.
- Multiplying a temperature on the Celsius scale as though it were a proper unit.
- Converting or comparing international units across different assays.
- Converting between mass and molar units without the molecular weight.
- Claiming full conformance while comparing strings literally.
- Using a unit that is valid UCUM but wrong for the LOINC property.

## Example prompt

> Our lab feed sends glucose as "mg/dl", WBC as "10^3/uL", and blood pressure as "mmHg". Give the valid UCUM strings, flag anything case-sensitive or wrongly written, and show the FHIR Quantity for each. Say which strings you could not confirm in the UCUM tables.

## Learn more

- UCUM specification: <https://ucum.org/ucum>
- UCUM license: <https://unitsofmeasure.org/license>
- UCUM on GitHub: <https://github.com/ucum-org/ucum>
- Schadow G, McDonald CJ, et al. Units of Measure in Clinical Information Systems. JAMIA 1999;6(2):151-162.
- Regenstrief Institute: <https://www.regenstrief.org/>
- Related skills: [[loinc-clinical-coding]], [[data-quality]], [[digital-health-guide]]
