# Getting Started


## Download and Install BaseX

[BaseX](http://basex.org/) is an open source XML database. This appication currently relies on several BaseX-specific functionalities. For Windows, the [Windows installer](http://basex.org/products/download/all-downloads/) is prefered. For Mac, [Homebrew](http://brew.sh/) is the most convenient method. The installation command is ```brew install basex```.

> Note: Installing BaseX may require that you update to Java 7. If so, install the [Java Runtime Environment (JRE)](https://java.com/en/download/) and try again.

### Installing the FunctX XQuery Function Module

This application currently expects the [FunctX XQuery Function Library](www.xqueryfunctions.com/xq/) to be installed in BaseX's XQuery Repository. This FunctX library may be installed as follows:

1. Open the BaseX GUI
2. Ensure that the Input Bar is available. Select View > Input Bar (this should be checked). Alternately, use ```ctrl/cmd + i``` to toggle the Input Bar on or off.
3. In the Input Bar, copy the following command: ```REPO INSTALL https://files.basex.org/modules/expath/functx-1.0.xar```

## Fork and Clone this Repository

Fork this repository and then Clone the forked version to your local desktop.

## Add CSV Data

To this repository, add a CSV file containing the data you wish to transfom into Srophe-compliant TEI XML files. For more information on how to structure your CSV file for transform, see [CSV Requirements, Specifications, and Guidelines]()

## Set Configuration File

Within the repository, open the file, `/parameters/config.xml`. For a complete guide to customizing and configuring the application, see [Basic Configuration and Customization]().

### Change the I/O Settings

Within the `config.xml` file, the following options, referred to by XPath, control the input and output behavior of the application:

1. `/meta/config/io/localRepositoryUrl` should contain the path to where the repository is stored locally, e.g. `C:\Users\me\Documents\GitHub\csv-to-srophe\`
2. `/meta/config/io/inputPath` should contain the **relative** path to the location of the input CSV file. This file should be stored within the repository's directory.
    - `/inputPath/@type` specifies the type of input. Currently, valid values are "csv" for CSV files or "collection" for a directory containing XML snippets. In most cases this should be set to "csv".
    - `/inputPath/@separator` specifies the character used as the separator in the CSV file. Valid values are: 'comma', 'tab', 'pipe' (referring to the character, '|'), or 'semicolon'.
3. `/meta/config/io/outputPath` should contain the path where transformed XML files should be stored. It is preferred that these be stored within the repository itself, in which case a relative path may be supplied. 
4. `/meta/config/io/fileOrConsole` controls whether the application stores the transformed XML records as files or returns them to BaseX GUI's console. For testing purposes, it may be preferable to set this to "console". In most cases, this should be "file".

### Setting the Collection Type

Within `config.xml`, the type of data record (e.g., persons, places, subjects) output by the application is controlled by `/meta/config/collectionType`. The collection type must be one of the values found in `/meta/config/collections/collection/@name`.

### Setting Responsibility Information

To credit whomever created the CSV data that is being processed by the script, use the following options, all found in `/meta/config/responsibility`:

1. `/meta/config/responsibility/creatorId` stores a unique identifier for the data creator. For Syriaca.org projects, this is the `@xml:id` used in http://syriaca.org/documentation/editors.xml (note that this URI base is controlled by `/meta/config/syriacaMetadata/editorUriBase`).
2. `/meta/config/responsibility/creatorNameString` stores the full name of the data creator as it should appear in publication.
3. `/meta/config/responsibility/respDescription` stores the string used in the tei:respStmt/tei:resp for crediting the data creator.
4. `/meta/config/responsibility/changeLog` stores the collection-specific change log message used in the tei:revisionDesc/tei:change for the creation of the record. The specific change log message is controlled by `/meta/config/collectionType` which in turn refers to a `/meta/config/collections/collection/@name`.

## Set BaseX Options and Run Transform

The application should now be configured to your local context and data. To run the transform, 

1. From the base repository, open `transform.xq` in BaseX.
2. Set BaseX's global options using the Input Bar (```ctrl/cmd + i``` toggles this on or off). Type ```SET Chop false``` in the Input Bar and press enter/return.
3. Press the Green 'run' button (or press ```ctrl/cmd + enter/return```) to run the query.

If the `fileOrConsole` option was set to "console", you should see these XML nodes appear in the Result pane. If `fileOrConsole` was set to 'file', you will not see any returns, but the files should now appear under the directory specified by `outputFilePath`.

## Next Steps

To learn more about customizing and configuring the application, especially updating the collection-specific templates, see [Basic Configuration and Customization]().

For further information on creating and using CSV inputs for this application, see [CSV Requirements, Specifications, and Guidelines]() and [Appendix 1: Index of TEI Elements and Associated CSV Header Names]().

To further customize and extend this application, see [Advanced Configuration and Customization]() and [Appendix 2: XQuery Module Documentation for App Extension and Development]().