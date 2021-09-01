Data provenance refers to a metadata record documenting the origin and transformations applied to data. 

Ultimately, we'd like to be able to automatically create provenance documents accompanying DataArray objects, recording
the methods and functions applied to generate a final output.

This of course raises a host of questions regarding
- granularity of provenance information 
- customization, i.e. adding layers of knowledge to the 'mechanical' operations (mean vs climatological mean)

Existing instances of provenance document use directed acyclic graphs (DAG) storing the entities, agents and activities involved in the production of a data set. Visualization tools can scale these graphs, hiding or showing levels of details. Provenance records typically rely on the PROV-O ontology, a grammar of expressions useful to describe provenance relationships. Actual provenance files can be created using a number of different *serializations*: PROV-XML, PROV-N, JSON, JSON-LD, etc. 

Existing provenance software such as 
- recipy
- sumatra
- aiida
- provenance
typically require users to wrap data objects and/or functions into a special purpose container that tracks provenance. 

MetaclipR has a different API, where functions from library climate4R each have an analog function that builds the provenance graph. A script can thus call the climate4R function, and then the same metaclipR function to create the data product and the provenance document. 

# Ontologies

- PROV-O
- metaclip
- provone

# Objectives

Although data provenance is not a new concept and is potentially very valuable to track bugs and ensure the scientific integrity of data products, there are few popular implementations in the wild. One possible explanation is that 




## Librairies to manipulate graphs
- rdflib
- ontospy
- prov