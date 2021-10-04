## Table of Contents
- [Introduction](#introduction)
- [Refine Services](#refine-services)
- [Getting Started](#getting-started)
  * [Selecting records](#selecting-records)
    + [Set](#set)
    + [Displayed records](#displayed-records)
    + [Select records](#select-records)
  * [Selecting a refinement service](#selecting-a-refinement-service)
- [Refining Records](#refining-records)
  * [Preview](#preview)
- [Settings](#settings)
  * [General](#general)
  * [Refine Services](#refine-services-1)
    + [Refinement Fields](#refinement-fields)
    + [Adding a Refine Service](#adding-a-refine-service)
- [Support and Issues](#support-and-issues)

## Introduction
[Data reconciliation](https://en.wikipedia.org/wiki/Data_validation_and_reconciliation) is the process by which data points from various sources are matched and normalized. The [Reconciliation API standard](https://www.w3.org/community/reconciliation/) defines an API that enables matching entities across data sources. [OpenRefine](http://openrefine.org)  (formerly Google Refine) is a popular tool for cleaning data and includes the ability to validate data against various reconciliation sources.

Alma Refine is a tool inspired by OpenRefine which enables the reconciliation of data fields in MARC records using services which implement the reconciliation API standard. Alma Refine is implemented as an [Ex Libris Cloud App](https://developers.exlibrisgroup.com/cloudapps) and is available for use within the Alma interface. The process for refining records in Alma is as follows:
* Identify the records you wish to refine and the service you wish to use
* Click _Begin Refining_ and the tool displays each record and the fields relevant for the selected service
* Select the reconciled data for each field
* Click _Save_ and the tool updates the text in each field and adds a `$0` or `$1` with the value's URI and saves the records to Alma

The sections below describe the functionality of the tool in detail.

## Refine Services
The following refine services are supported in the Alma Refine tool.
* [**Getty Vocabularies**](https://www.getty.edu/research/tools/vocabularies/): The Getty Vocabularies contain structured terminology for art, architecture, decorative arts, archival materials, visual surrogates, conservation, and bibliographic materials.  
* [**GeoNames**](https://www.geonames.org): The GeoNames geographical database covers all countries and contains over eleven million placenames that are available for download free of charge.
* [**Wikidata**](https://www.wikidata.org/wiki/Wikidata:Main_Page): Wikidata is a free and open knowledge base that can be read and edited by both humans and machines. Wikidata acts as central storage for the structured data of its Wikimedia sister projects including Wikipedia, Wikivoyage, Wiktionary, Wikisource, and others.
* [**GND**](https://lobid.org/gnd/reconcile): An OpenRefine service which exposes the [GND Integrated Authority File](https://www.dnb.de/EN/Professionell/Standardisierung/GND/gnd_node.html) maintained by the German National Library.
* [**BNF**](https://data.bnf.fr/en/semanticweb): The authority file of the French National Library (Bibliothèque nationale de France) is aggregated in [VIAF](http://viaf.org) and exposed by the [conciliator service](https://github.com/codeforkjeff/conciliator). _The BNF is currently in beta._

Additional refine services can be added. See [below](#adding-a-refine-service) for more details.

## Getting Started
First, be sure the app is installed in your Alma instance. For instructions on how to find and install Cloud Apps, see the Alma online help.

Once installed, you can open the Alma Refine app within the Cloud Apps panel.

### Selecting records
There are three ways to select the records you wish to refine.

#### Set
Select a saved set from the Alma set managmenet functionality. To find a set, type some of the name of an "All titles" set and select it from the displayed options.

![Select Set](images/set.png)

#### Displayed records
Perform a repository search in Alma. Alma Refine will recognize that Alma is displaying search results and will offer the option to refine all of the records displayed on the page.

![Displayed Records](images/displayed-records.png)

#### Select records
Perform a repository search in Alma. Alma Refine will recognize that Alma is displaying seach results and will offer the option to select records. Click the checkbox next to the records you wish to refine (or check the "select all" box at the top). You can paginate through records in Alma and use Alma Refine to continue to add records to the refine list.

![Select Records](images/select-records.png)

### Selecting a refinement service
Select the refine service that you wish to use to refine your records.

![Select Refine Service](images/select-service.png)

Click the _Begin Refining_ button to start the refining process.

## Refining Records

The refine records interface is best viewed in full screen. Change to the full screen layout by clicking the expand button. 

![Expand](images/expand.png)

After you click the _Begin Refining_ button, Alma Refine will display the initial selected records and the fields from each record that are relevant for the selected refine service. 

![Refine Records](images/refine.png)

For each field, Alma displays the results from the refine service for the value in the field. Depending on configuration, text from additional subfields may be displayed when hovering your cursor over the field's current value.

Select the desired value from the drop down list. When you select a refined value, Alma Refine updates the value in the record's field ("term correction") and adds a `$0` or `$1` with the URI from the service. It's also possible to disable term correction for the service in Settings. Page through the records and select the values for each field. When you've finished refining, click the _Save_ button and Alma will update bibliographic records.

### Preview
Some services offer a preview option. Hover your mouse over the text of the term and Alma Refine will display the term's preview from the service.

![Preview from the Getty vocabularies](images/preview-getty.png)

![Preview from GeoNames](images/preview-geonames.png)

## Settings
Alma Refine offers the option to customize settings used by the app. To access the settings screen, click the icon next to the app name and click the gearbox. 

![Settings icon](images/settings-icon.png)

When you are finished customizing the settings, click the _Save_ button at the bottom of the screen, then click _Back_ to return to the Refine app. You can also restore the default settings with the _Restore default_ button.

![Settings](images/settings.png)

### General
The following options are available in the General section:
* _Apply refinements to all similar values_: If there are other fields with the same value, apply the selected refinement to those fields as well

### Refine Services
This section allows you to customize the settings of the refine services. The following options are available:
* _Name_: The name which is displayed in the service selection list.
* _Service URL_: The URL of the service. 
* _Prefix_: The prefix value to be used in the URI which is added in the subfield. By default, Alma Refine will use the services preview URL.
* _URI Subfield_: Subfield in which to place the URI according to the MARC standard.
* _Correct term_: Whether to update the relevant value in the bibliographic record with the term from the refine service.

#### Refinement Fields
This section allows you to add, remove, and customize the MARC fields which are relevant for the refinement service. The following options are available:
* _Tag_: The MARC field tag. This field supports wildcards, such as `1xx`.
* _Subfield_: The subfield, i.e. `a`
* _Indexes_: Select the indexes to search in the service. Leaving the field blank will result in no index being sent to the service
* _Hint subfields_: This option specifies additional subfields to be displayed in a "Tooltip" when refining the field. Type the value you wish to add and press "enter".
* _Subfield 2_: To limit the relevant fields to be refined, specify values for the `$2` subfield. Type the value you wish to add and press "enter".

To remove the field, click the _x_ icon in the field header. To add a new field, click the _Add field_ button.

### Adding a Refine Service
To add a new refine service, click the _Add refine service_ button. Specify a name and a service URL, click OK, then continue configuring the additional fields for the newly added service.

![Settings Services](images/settings-service.png)

## Support and Issues
If you need help with this app, you can open an [issue in Github](https://github.com/jweisman/alma-refine/issues).