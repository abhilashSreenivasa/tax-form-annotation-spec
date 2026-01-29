# How to Use the Annotation Specification

This repository contains a JSON-based specification for annotating
fields (boxes) on a U.S. tax form.

## Inputs

1. A blank tax form PDF (e.g., IRS Form 1040)
2. A tax data object containing the values to be printed on the form
3. The annotation specification (`annotation-spec.json`)

## Usage Flow

1. Load `annotation-spec.json`
2. Load the tax data object
3. For each field in the specification:
   - Resolve the value using `dataPath`
   - Render the value inside the defined box using the formatting rules

## Example

Given the data path `taxpayer.name.first`, the rendering engine retrieves
the value from the tax data object and prints it inside the box defined
for that field.

## Sample Data

The file `sample-tax-data.json` is provided to illustrate the expected
structure of the tax data object. It is not required at runtime.
