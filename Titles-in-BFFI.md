BFFI handles titles somewhat different compared to BIBFRAME. We have only one class, [bffi:Title](https://schema.finto.fi/bffi/#Title), for all types of titles. The instances of bffi:Title are located in four value vocabularies in the Finnish Metadata Thesaurus. These are listed below.

NOTE: The MTS links below are subject to change.

# Value vocabularies for bffi:Title

## Titles of Works
* Preferred title of work (a bffi:Title)  (mts:m1628  ~  [bf:Title](https://id.loc.gov/ontologies/bibframe.html#c_Title))
* Variant title of work  (a bffi:Title)  (mts:m437 ~ [bf:VariantTitle](https://id.loc.gov/ontologies/bibframe.html#c_VariantTitle))
* Key title  (a bffi:Title only for bffi:SerialWork)   (mts:m263 ~ [bf:KeyTitle](https://id.loc.gov/ontologies/bibframe.html#c_KeyTitle))  

## Titles of Expressions
* Preferred title of expression  (mts TBA ~ [bf:Title](https://id.loc.gov/ontologies/bibframe.html#c_Title))
* Variant title of expression  (mts TBA ~ [bf:VariantTitle](https://id.loc.gov/ontologies/bibframe.html#c_VariantTitle))

## Titles of Manifestations 
* Title proper  (mts:m646 ~ [bf:Title](https://id.loc.gov/ontologies/bibframe.html#c_Title)) - (seeAlso: [rdam:P30156](http://rdaregistry.info/Elements/m/P30156))
* Parallel title proper (mts:m220  ~ [bf:ParallelTitle](https://id.loc.gov/ontologies/bibframe.html#c_ParallelTitle))
* Abbreviated title (mts:m519 ~ [bf:AbbreviatedTitle](https://id.loc.gov/ontologies/bibframe.html#c_AbbreviatedTitle))  -  (seeAlso: [rdam:P30131](http://rdaregistry.info/Elements/m/P30131)) 
* Variant title of manifestation  (mts:m1475 ~ [bf:VariantTitle](https://id.loc.gov/ontologies/bibframe.html#c_VariantTitle)) - (seeAlso: [rdam:P30128](http://rdaregistry.info/Elements/m/P30128))
  * types of variant titles are listed with bffi:titleNote. (see below)
* Title proper of series  (only Manifestations of bffi:Series)  (mts:m1426) -  ([rdam:P30157](http://rdaregistry.info/Elements/m/P30157) "has title of series")
* Parallel title of series  (only Manifestations of bffi:Series) (mts? [rdam:P30204](http://rdaregistry.info/Elements/m/P30204) )

## Titles of Items
* Preferred title of item (rdai:P40085)
* Variant title of item (rdai:P40086)

# bffi:TitleNote  "Note on title"

bffi:TitleNote is a subclass of bffi:Note and the values for it are located in the Metadata Thesaurus at mts:m333 (subject to change). This may be used for any title, usually used for types of variant titles. The corresponding RDA property is [rdam:P30063](http://rdaregistry.info/Elements/m/P30063) "has note on title".

Examples of values:

* Collective title  (mts:m928 ~[ bf:CollectiveTitle](https://id.loc.gov/ontologies/bibframe.html#c_CollectiveTitle))  
  * Scope note: "Use only for bffi:AggregatingWork, bffi:AggregatingExpression".
  * See also Conventional collective title (a skos:Collection [mts:m1374](http://urn.fi/URN:NBN:fi:au:mts:m1374)) Titles used for collections.
  * See also Common title (([mts:m523](http://urn.fi/URN:NBN:fi:au:mts:m523))
* Earlier title proper (mts:m1319)
* Devised title (rdaterm:1036)
* Title types listed for the MARC field 246 2nd indicator:
  * Parallel title  (indicator value "1") 
  * Distinctive title (2)   
  * Other title (3)
  * Cover title (4)
  * Added title page title (5)
  * Caption title (6)
  * Running title (7) 
  * Spine title (8)

# bffi:TitleSource  "Source of title" 

bffi:TitleSource is a subclass of bffi:Source. This source is used only for the "Title proper" of a manifestation. 

A value vocabulary for this class will be available in the Metadata Thesaurus as  "Note on the source of title proper" (mts:m1685). The values are local RDA-terms.

Examples
* Title from cover  (a skos:Concept, bffi:TitleSource) - (mts:m1529) This is a local RDA concept.
* Title form record  (mts:m998)