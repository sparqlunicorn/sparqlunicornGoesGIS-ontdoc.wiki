This page summarizes supported vocabularies and shows example screenshots of data visualizations that these vocabularies produce in the HTML default template view.

## Geo Vocabularies

Geospatial vector data is usually visualized using a Leaflet instance which will be generated on every page which is linked to one of the following geovocabularies:

* [GeoSPARQL Vocabulary](https://opengeospatial.github.io/ogc-geosparql/) supporting WKTLiterals and GeoJSONLiterals
* [W3CGeo](https://www.w3.org/2003/01/geo/) for latitude and longitude coordinates in RDF

## SOSA Observations

[SOSA](https://www.w3.org/TR/vocab-ssn/) Observations can be grouped in sosa:ObservationCollection instances.
If done so, a sosa:ObservationCollection will be visualized as a Chart on its respective HTML rendering.

## Ontolex-Lemon Dictionaries

[Ontolex-Lemon](https://www.w3.org/2019/09/lexicog/) is a standard for the representation of dictionaries in Linked Open Data.
Lexicons, i.e. collections of lexical entries in RDF are visualized as searchable tables, which contain lexical entries, forms and senses of the respective lexical entries included.
The dictionary may be exported in JSON directly.

