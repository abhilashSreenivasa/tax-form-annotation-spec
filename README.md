# Tax Form Annotation Specification

This repository contains a JSON-based specification for annotating
fields (boxes) on a U.S. tax form, such as IRS Form 1040.

The goal of this specification is to describe **where** values should
be placed on a form, **how** they should be formatted, and **which**
values from a tax data object should be rendered in each box.

This specification is intentionally focused on **layout and data binding**
only. It does not include tax calculations, validation rules, or PDF
rendering logic.

---

## Problem Being Solved

A blank tax form (PDF) contains many boxes where values must be printed.
A computer does not inherently know:

- where each box is located on the form
- which value belongs in which box
- how the value should be displayed (alignment, font, formatting)

This specification defines a **declarative mapping** between:
- a tax data object (input values)
- rectangular boxes on a form (layout)
- formatting rules (presentation)

A separate rendering application can use this specification to print
values on top of the form using its own implementation.

---

## Design Overview

The core concepts in the specification are:

- **Fields**  
  Each field represents a single box on the form.

- **Box**  
  A box is a rectangular area defined by `x`, `y`, `width`, and `height`
  coordinates.

- **Data Path**  
  Each field references a value in a tax data object using a dot-notation
  path (e.g. `taxpayer.name.first`).

- **Formatting**  
  Basic presentation rules such as font, size, alignment, and masks.

---

## Coordinate System

- Coordinates are expressed in **PDF points**
- Origin is the **top-left corner** of the page
- 1 point = 1/72 of an inch

The coordinates included in this repository are **illustrative examples**.
In a real system, these values would be calibrated from the actual PDF
template.

---

## Scope Decisions

### Included
- Explicit box definitions
- Text, currency, and checkbox field types
- Simple conditional rendering (e.g. checkbox marked if value matches)
- Nested data paths

### Intentionally Excluded
- Tax calculations
- Validation logic
- PDF rendering instructions
- Business rules

These responsibilities are assumed to be handled outside of the
annotation specification.

---

## Sample Data

The file `sample-tax-data.json` is included to illustrate the **expected
shape** of the tax data object.

It is provided for documentation and clarity only and is **not required**
at runtime.

---

## Future Enhancements (Out of Scope)

Possible future extensions could include:
- Additional field types (dates, tables, multi-line text)
- Overflow handling
- Different language and number format support. 
- Repeating sections

These were intentionally excluded to keep the specification focused and
easy to reason about.

---

## Summary

This repository demonstrates a clean, extensible way to annotate boxes
on a tax form using a declarative JSON specification, enabling a
rendering system to place values accurately and consistently.
