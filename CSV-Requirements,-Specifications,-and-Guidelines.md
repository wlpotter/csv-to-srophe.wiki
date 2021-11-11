This page contains information for setting up a CSV spreadsheet for use with the CSV-to-Srophe application.

# Columns Available for Any Entity

## Required

- URI
- headword(s)
- sourceUri, citedRange, citationUnit (must have at least one)


## Optional

- name(s)
- abstract(s)
- relation
- idno
- newOrAppend
- note? (currently unsupported)

# Entity-Specific Columns

## Places

### Required

- placeType

### Optional

- location(s)?
    - nested location
- date(s)?

## Persons

### Required

### Optional

- alphabetize headword(s)
- sex
- trait
- saint/author/anonymous (=role?) (not currently supported)
- anonymous description
- date(s)

# Best Practices for Exporting a Spreadsheet as a CSV File