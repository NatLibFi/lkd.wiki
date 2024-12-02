Notes:

- We have included in the BFFI data model some of the BFLC classes or properties entities which were considered necessary for the Finnish content description and MARC-conversions.
- All classes and properties of the BFFI data model are mapped to BIBFRAME in one way or another.  
- We will provide a separate mapping file which has a mapping of all BIBFRAME classes and properties to the BFFI data model.
- Several BFFI classes will have their  values provided as a controlled value vocabulary. These will be available in the The Finnish Metadata Thesaurus <http://urn.fi/URN:NBN:fi:au:mts:>.

## Titles

We decided not to use the subclasses of [bf:Title](https://id.loc.gov/ontologies/bibframe.html#c_Title). Instead, any entry from the Finnish Metadata Thesaurus defined as [bffi:Title](https://schema.finto.fi/bffi/#Title) may be used.

`bf:AbbreviatedTitle`
`bf:CollectiveTitle`
`bf:KeyTitle`
`bf:ParallelTitle`
`bf:TransliteratedTitle`
`bf:VariantTitle`
`bf:AbbreviatedTitle`
`bf:CollectiveTitle`
`bf:KeyTitle`
`bf:ParallelTitle`
`bf:TransliteratedTitle`
`bf:VariantTitle`

Similarly we do not use the datatype property variantType since we use a controlled list of title types

`bf:variantType`

## Identifiers

The subclasses of bf:Identifier. There will be a corresponding list of identifiers in the Metadata Thesaurus (typed as bffi:Identifier).  These will be mapped with the corresponding instances of the Standard Indentifiers scheme at http://id.loc.gov/vocabulary/identifiers

`bf:AccessionNumber`
`bf:Ansi`
`bf:AudioIssueNumber`
`bf:Barcode`
`bf:Coden`
`bf:CopyrightNumber`
`bf:DissertationIdentifier`
`bf:Doi`
`bf:Ean`
`bf:Eidr`
`bf:Fingerprint`
`bf:Gtin14Number`
`bf:Hdl`
`bf:Isan`
`bf:Isbn`
`bf:Istc`
`bf:Iswc`
`bf:Lccn`
`bf:LcOverseasAcq`
`bf:MatrixNumber`
`bf:MusicDistributorNumber`
`bf:MusicPlate`
`bf:MusicPublisherNumber`
`bf:Nbn`
`bf:OclcNumber`
`bf:PostalRegistration`
`bf:PublisherNumber`
`bf:ReportNumber`
`bf:ShelfMark`
`bf:Sici`
`bf:StockNumber`
`bf:Strn`
`bf:StudyNumber`
`bf:Upc`
`bf:Urn`
`bf:VideoRecordingNumber`

* ## Relationships

* The following relationship properties are replaced by entries  in the Finnish Metadata Thesaurus defined as a corresponding instance of [bffi:Relationship](https://schema.finto.fi/bffi/#Relationship).  These will have equivalents in the scheme: http://id.loc.gov/vocabulary/relationship

`bf:absorbed `
`bf:absorbedBy`
`bf:absorbedInPart`
`bf:absorbedInPartBy`
`bf:accompaniedBy`
`bf:accompanies`
`bf:catalogue`
`bf:catalogueOf`
`bf:continuedBy`
`bf:continuedInPartBy`
`bf:continues`
`bf:continuesInPart`
`bf:derivativeOf`
`bf:findingAid`
`bf:findingaidOf`
`bf:hasDerivative`
`bf:hasEquivalent`
`bf:hasPart`
`bf:hasReproduction`
`bf:hasSeries`
`bf:hasSubseries`
`bf:index`
`bf:indexOf`
`bf:issuedWith`
`bf:mergedToForm`
`bf:mergerOf`
`bf:originalVersion`
`bf:originalVersionOf`
`bf:partOf`
`bf:precededBy`
`bf:replacedBy`
`bf:replacementOf`
`bf:reproductionOf`
`bf:separatedFrom`
`bf:seriesOf`
`bf:splitInto`
`bf:subcollection`
`bf:subcollectionOf`
`bf:subseriesOf`
`bf:succeededBy`
`bf:translation`
`bf:translationOf`

* ## Ensembles and instruments

* All music classes and propertes related to MARC 048 field in the MARC2BIBFRAME conversion, which is not used in Finland. In the Finnish content description, the field 382 is used and it converts to values of [bffi:MusicMedium](https://schema.finto.fi/bffi/#MusicMedium) class.

`bf:Ensemble` → replaced by bffi:ChoreographicMedium

`bf:MusicEnsemble` → replaced by bffi:MusicMedium

`bf:MusicInstrument` →  bffi:MusicMedium

`bf:MusicVoice` →  bffi:MusicMedium

`bf:ensemble` → bffi:musicMedium

`bf:instrument` → bffi:musicMedium

`bf:voice` → bffi:musicMedium

`bf:ensembleType`

`bf:instrumentalType`

`bf:voiceType`

## Note types

Specific bf:Note properties, not used in the Finnish implementation since we use a controlled list of types for notes and do not want links back from notes

`bf:noteType`
`bf:noteFor`

## Subseries 

Two properties that are related to those deprecated from Official RDA

`bf:subseriesEnumeration`
`bf:subseriesStatement`

## Inverse properties 

Inverse properties are not used in content description

`bf:contributionOf`
`bf:materiaOf`
`bf:appliedMaterialOf `
`bf:baseMaterialOf`

## Miscellaneous

`bf:provisionActivityStatement `- replaced by more exact properties, e.g., bffi:publicationStatement.

`bf:review` - the corresponding MARC field is not used in Finland

`bf:Review`- the corresponding MARC field is not used in Finland
