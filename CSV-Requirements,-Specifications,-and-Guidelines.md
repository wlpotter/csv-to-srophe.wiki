This page contains information for setting up a CSV spreadsheet for use with the CSV-to-Srophe application.

# Columns Available for Any Entity

## Required

### URI

- column description: Contains a unique identifier for use as a URI. Within a given entity-type this must be a unique value. Across entity-types, the entity-specific URI base (see "entity-specific-notes" below) should handle disambiguation. Cf. [Syriaca.org's URI Documentation](https://syriaca.org/documentation/uris.html)
- column name declaration: `uri`
- column name example: `uri`
- number allowed: one
- is enumerated: no
- cell value type, constraints, etc.: integer
- cell value constraints: must contain the numerical portion of the row's URI. Must be unique per row and should not 
- cell value example: `3774`
- is sourced: no
- general usage notes: Used to create the unique identifier, stored in a tei:idno, for the entity described by the CSV row. It is passed to the template:merge-template() function to create the tei:publicationStmt/tei:idno element.
- entity specific notes: The entity-specific base URI is specified in the config.xml file under the `/meta/config/collections/collection/@record-URI-base` of the `//collection/@name` that matches the text node of `/meta/config/collectionType`.
    - persons: Stored in `/tei:TEI/tei:text/tei:body/tei:listPerson/tei:person/tei:idno[@type="URI"][1]`
    - places: Stored in `/tei:TEI/tei:text/tei:body/tei:listPlace/tei:place/tei:idno[@type="URI"][1]`

### Headword(s)

- column description: Contains the forms of an entity name designated as the canonical form for use in record titles, searching, etc. See [Syriaca.org's Documentation for Headwords](https://syriaca.org/documentation/headwords.html)
- column name declaration: `headword.langCode`
- column name example: `headword.en`; [ISO 639-2 Language Codes](https://www.loc.gov/standards/iso639-2/php/code_list.php) are preferred; 3-digit codes may be used when needed.
- number allowed: one-or-more; only one headword is permitted per language code.
- is enumerated: no
- cell value type: string
- cell value constraints: none
- cell value example: `Edessa`
- is sourced: yes
- general usage notes: Used to create the name elements tagged with `@srophe:tags="#syriaca-headword"`.
- entity specific notes:
    - persons: Stored as tei:persName elements
    - places: Stored as tei:placeName elements

### sourceUri.x

- column description: Contains either a full bibl URI or the unique alphanumeric portion of such for a bibliographic citation of the data in the column name specified to the right of the dot ('.'). Each row must have at least one non-empty source URI column.
- column name declaration: `sourceUri.x`
- column name example: `sourceUri.headword.en`
- number allowed: one-or-more; only one source URI is permitted per sourced column (i.e., only one sourceUri.x but sourceUri.y, etc. are permitted along with sourceUri.x)
- is enumerated: no
- cell value type: alphanumeric string | URI
- cell value constraints: must either be a full bibl URI or the unique alphanumeric portion of a bibl URI
- cell value example: `669`
- is sourced: no
- general usage notes: Used to create both the `@source` attributes and the tei:bibl elements for a record. The [citedRange.x](#citedRange-x) and [citationUnit.x](citationUnit-x] are also used in constructing these attribute and elements.

### citedRange.x

- column description: Contains one or more cited ranges within a given bibliographic source (identified by sourceUri.x)
- column name declaration: `citedRange.x`
- column name example: `citedRange.headword.en`
- number allowed: one-or-more; only one cited range is permitted per sourced column (i.e., only one citedRange.x but citedRange.y, etc. are permitted along with citedRange.x)
- is enumerated: no
- cell value type: one-or-more, character separated strings
- cell value constraints: The number of strings must match the number in citationUnit.x
- cell value example: `336-395#Edessa`
- is sourced: no
- general usage notes: Used to create both the `@source` attributes and the tei:bibl elements for a record. The [sourceUri.x](#sourceUri-x) and [citationUnit.x](citationUnit-x] are also used in constructing these attribute and elements.

### citationUnit.x

- column description: Contains one or more units (page, column, volume, entry, etc.) within a given bibliographic source (identified by sourceUri.x)
- column name declaration: `citationUnit.x`
- column name example: `citationUnit.headword.en`
- number allowed: one-or-more; only one citation unit is permitted per sourced column (i.e., only one citationUnit.x but citationUnit.y, etc. are permitted along with citationUnit.x)
- is enumerated: no
- cell value type: one-or-more, character separated strings
- cell value constraints: The number of strings must match the number in citedRange.x
- cell value example: `p#entry`
- is sourced: no
- general usage notes: If left blank, the default unit is supplied as 'p', for page(s). Used to create both the `@source` attributes and the tei:bibl elements for a record. The [sourceUri.x](#sourceUri-x) and [citedRange.x](citedRange-x] are also used in constructing these attribute and elements.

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