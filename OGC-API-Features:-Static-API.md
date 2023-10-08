The OGC API Features static API exposes the following API calls:

* /index.json Landing Page in JSON Format
* /api/index.json OpenAPI documentation of the OGC API Features API
* /collections/index.json List FeatureCollections defined in the static API
* /collections/{id}/index.json List a data schema for items present in the feature collection with name {id}
* /collections/{id}/items/index.json List items included in the feature collection with identifier {id}
* /collections/{id}/items/{fid}/index.json Return the feature with feature id {fid} in FeatureCollection {id}

This API configuration allows to return the data saved in its respective coordinate reference system but does not allow for the following functions, which are usually available in an OGC API Features API:
* Returning geodata in a different coordinate reference system
* Execution of CQL functions for filtering data (Always all data, or the result of the CQL expression * will be returned)

An example of the static version of OGC API Features can be found in this repository: https://github.com/archaeolink/SPP1630Harbours-RDF

This static API can be accessed in QGIS using the following link: https://archaeolink.github.io/SPP1630Harbours-RDF/index.json

* API Definition: https://archaeolink.github.io/SPP1630Harbours-RDF/api/

