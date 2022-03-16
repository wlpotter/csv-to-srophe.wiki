# Getting Started

The following instructions walk through how to begin using the transform application from scratch through running your first transform and interpreting the results. Also included are instructions for [configuring the taxonomy index output](#configuring-the-taxonomy-index).

## Download and Install BaseX

[BaseX](http://basex.org/) is an open source XML database. This appication currently relies on several BaseX-specific functionalities. For Windows, the [Windows installer](http://basex.org/products/download/all-downloads/) is prefered. For Mac, [Homebrew](http://brew.sh/) is the most convenient method. The installation command is ```brew install basex```.

> Note: Installing BaseX may require that you update to Java 7. If so, install the [Java Runtime Environment (JRE)](https://java.com/en/download/) and try again.

### Installing the FunctX XQuery Function Module

This application currently expects the [FunctX XQuery Function Library](www.xqueryfunctions.com/xq/) to be installed in BaseX's XQuery Repository. This FunctX library may be installed as follows:

1. Open the BaseX GUI
2. Ensure that the Input Bar is available. Select View > Input Bar (this should be checked). Alternately, use ```ctrl/cmd + i``` to toggle the Input Bar on or off.
3. In the Input Bar, copy the following command: ```REPO INSTALL https://files.basex.org/modules/expath/functx-1.0.xar``` and press `enter/return`.

## Fork and Clone this Repository

Fork this repository and then Clone the forked version to your local desktop. Instructions for forking repositories may be found [here](https://docs.github.com/en/get-started/quickstart/fork-a-repo).

## Add CSV Data

To this repository, add a CSV file containing the data you wish to transfom into Srophe-compliant TEI XML files. For more information on how to structure your CSV file for transform, see [CSV Requirements, Specifications, and Guidelines](https://github.com/wlpotter/csv-to-srophe/wiki/CSV-Requirements,-Specifications,-and-Guidelines) (_in progress_).

If the data to transform is stored in Google Sheets, [LibreOffice](https://www.libreoffice.org/) is recommended for conversion to a CSV format.

1. Copy Google sheet data into the LibreOffice Calc application
2. Using `File > Save as`, save the data to the locally cloned repository using the ".csv" file extension
3. Set the options in the pop-up window and press `OK`
    - UTF-8 is the preferred character set
    - The field delimiter must match that set in step two of [Change the I/O Settings](#change-the-io-settings), below
    - use the `"` character (double-quote) as the string delimiter
    - check option "save contents as shown" (other options may be left unchecked)

## Set Configuration File

Within the repository, open the file, `/parameters/config.xml`. For a complete guide to customizing and configuring the application, see [Basic Configuration and Customization]() (_under development_).

### Change the I/O Settings

Within the `config.xml` file, the following options, referred to by XPath, control the input and output behavior of the application:

1. `/meta/config/io/localRepositoryUrl` should contain the path to where the repository is stored locally
    - Note: `/meta/config/io/remoteRepositoryUrl` is available as a backup, if needed, but the preferred method is to clone the full repository to your local drive.
    - Example: `C:\Users\me\Documents\GitHub\csv-to-srophe\`
2. `/meta/config/io/inputPath` should contain the **relative** path to the location of the input CSV file. This file should be stored within the repository's directory.
    - Example: `/in/taxonomy_2022-03-10.csv`
    - `/inputPath/@type` specifies the type of input. Currently, valid values are "csv" for CSV files or "collection" for a directory containing XML snippets. In most cases this should be set to "csv".
    - `/inputPath/@separator` specifies the character used as the separator in the CSV file. Valid values are: 'comma', 'tab', 'pipe' (referring to the character, '|'), or 'semicolon'.
3. `/meta/config/io/outputPath` should contain the path where transformed XML files should be stored. It is preferred that these be stored within the repository itself, in which case a relative path may be supplied.
    - Example: `out/subjects/2022-03-10/`
    - Note: the final forward-slash is required
4. `/meta/config/io/fileOrConsole` controls whether the application stores the transformed XML records as files or returns them to BaseX GUI's console. For testing purposes, it may be preferable to set this to "console". In most cases, this should be "file".

### Setting the Collection Type

Within `config.xml`, the type of data record (e.g., persons, places, subjects) output by the application is controlled by `/meta/config/collectionType`. The collection type must be one of the values found in `/meta/config/collections/collection/@name`.

### Setting Responsibility Information

To credit whomever created the CSV data that is being processed by the script, use the following options, all found in `/meta/config/responsibility`:

1. `/meta/config/responsibility/creatorId` stores a unique identifier for the data creator. For Syriaca.org projects, this is the `@xml:id` used in http://syriaca.org/documentation/editors.xml
    - Note that this URI base is controlled by `/meta/config/syriacaMetadata/editorUriBase`
    - Example: "wpotter"
2. `/meta/config/responsibility/creatorNameString` stores the full name of the data creator as it should appear in publication
    - Example: "William L. Potter"
3. `/meta/config/responsibility/respDescription` stores the string used in the `tei:respStmt/tei:resp` for crediting the data creator
    - Example: "URI minted and initial data collected by"
4. `/meta/config/responsibility/changeLog` stores the collection-specific change log message used in the `tei:revisionDesc/tei:change` for the creation of the record. The specific change log message is controlled by `/meta/config/collectionType` which in turn refers to a `/meta/config/collections/collection/@name`
    - Example: "CREATED: person"

For additional configuration steps for Taxonomy creation, see [Configuring the Taxonomy Index](#configuring-the-taxonomy-index) below.

## Set BaseX Options and Run Transform

The application should now be configured to your local context and data. To run the transform, 

1. From the base repository, open `transform.xq` in BaseX.
2. Set BaseX's global options using the Input Bar (```ctrl/cmd + i``` toggles this on or off). Type ```SET Chop false``` in the Input Bar and press enter/return.
3. Press the Green 'run' button (or press ```ctrl/cmd + enter/return```) to run the query.

### Understanding Return Messages

The script returns several pieces of information depending on the status of the `fileOrConsole` configuration variable. 

1. Error Messages and Warnings
    - Regardless of the status of `fileOrConsole`, the script may return a set of error messages. For a full list of possible errors and warnings, see [Error Codes and Warnings]() (_under development_). A few key errors are given below.
2. URI Exists Error

A given entity-type may have an associated index of existing URIs, which is declared in the `config.xml` file at `/meta/config/collections/collection/@index`. If a transformed CSV data row is assigned a URI that exists already in the index, the following error is returned (where $docUri is the URI that is a duplicate):

```
<error type="error">
  <desc>This record already exists in data</desc>
  <recordUri>$docUri</recordUri>
</error>
```

As this is an `@type="error"`, the corresponding record was not saved to disk or returned to console.

3. Index Unavailable Error(s)

If an entity does not have an associated index declared at `/meta/config/collections/collection/@index` in `config.xml`, the following warning is returned:

```
<error type="warning">
  <desc>No index available for the selected entity type. Records created may have duplicate URIs.</desc>
</error>
```

If the index could not be retrieved from the server, the following warning is returned (where $response is the HTML header response):

```
<error type="warning">
  <desc>Unable to retrieve index from server. Records created may have duplicated URIs.</desc>
  {$response}
</error>
```

Note: in both cases, since these errors are `@type="warning"`, the affected records are **still** returned to console or saved to disk, but the user should verify manually that no duplicate URIs were minted during the transform run.

4. Returned XML Snippets
    - If the `fileOrConsole` option was set to "console", you should see these XML nodes appear in the Result pane. 
    - If `fileOrConsole` was set to 'file', you will not see any returns, but the files should now appear under the directory specified by `outputFilePath`.
5. Taxonomy Index
    - If the selected entity-type is "subjects", the constructed taxonomy index will appear in the Result pane when `fileOrConsole` is set to "console"
    - If `fileOrConsole` is set to "file", the index will be stored where specified in the taxonomy configuration options (see [Configuring the Taxonomy Index](#configuring-the-taxonomy-index) below)

## Configuring the Taxonomy Index

When transforming the subjects entity-type, the application performs the additional task of generating the taxonomy outline (see [issue #37](https://github.com/wlpotter/csv-to-srophe/issues/37)).

The configuration options for the taxonomy are stored in `/parameters/config-taxonomy.xml`. The following options are available (referenced by Xpath)

1. `/meta/config/io/outputPath` gives the path where the XML file for the index should be stored
    - Example: `out/subjects/2022-03-10/index/`
    - Note: it should be given as a relative path from the repository base, and should end in a "/" character
2. `/meta/config/io/outputFileName` gives the name of the resulting XML index file
    - Example: `taxonomyIndex.xml`
    - Note: this and the above are only used when the `fileOrConsole` option is set to "file"
3. `/meta/config/taxonomy` stores an outline of the generated taxonomy that is populated with matching data according to the following rules.
    - each `listURI/@type` should be the unique part of the keyword URI for the broader concept. Subjects are matched based on the `tei:relation[@name="skos:Broader"]` where the `@passive` attribute is the keyword URI corresponding to the `listURI/@type`. The list is populated with the `@active` attribute for the records that match.
        - Example: `<listURI type="fields-of-study"/>`
    - `@includeRelationshipType` is a boolean value and, when set to "true", returns the `//tei:note[@type="relationshipType"]/@subtype` value ("directed" or "mutual") as an `@ana` value on the nested `<uri>` element.
        - Example: `<listURI type="qualifier-relationships" includeRelationshipType="true"/>`
        - Note: this attribute only needs to be included when its value is "true". Otherwise, it can be left off the listURI element.
    - `listURI[@type="relationships"]` is an exception to the general rule. Rather than matching on the `@type`, it instead matches on any of the child `<broader>` elements' text nodes.
        - Example: `<broader>http://syriaca.org/keyword/alliance-with</broader>`
    - Note: A list of all keywords is automatically generated and stored under `listURI[@type="taxonomyAllURIs"]`, so this does not need to be included in the config.

## Next Steps

To learn more about customizing and configuring the application, especially updating the collection-specific templates, see [Basic Configuration and Customization]() (_under development_).

For further information on creating and using CSV inputs for this application, see [CSV Requirements, Specifications, and Guidelines]() (_in progress_) and [Appendix 1: Index of TEI Elements and Associated CSV Header Names]() (_under development_).

To further customize and extend this application, see [Advanced Configuration and Customization]() (_under development_) and [Appendix 2: XQuery Module Documentation for App Extension and Development]() (_under development_).