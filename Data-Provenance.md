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

## PROV-O
W3C recommended standard ontology for provenance. The starting point is made of these objects: 
- prov:Entity  
- prov:Activity  
- prov:Agent

and relations: 
- prov:wasGeneratedBy
- prov:wasDerivedFrom  
- prov:wasAttributedTo  
- prov:startedAtTime  
- prov:used  
- prov:wasInformedBy  
- prov:endedAtTime  
- prov:wasAssociatedWith  
- prov:actedOnBehalfOf

## ProvONE
ProvONE is defined as an extension of PROV, aiming to capture the most relevant information concerning scientific workflow computational processes, and providing extension points to accommodate the specificities of particular scientific workflow systems.
https://www.semanticscholar.org/paper/ProvONE%3A-extending-PROV-to-support-the-DataONE-Cao-Jones/819971a7f4fd83d1f585d253f6d496ea7e763540

## ProvONE+
https://link.springer.com/chapter/10.1007/978-3-030-62008-0_30

## metaclip
METAdata for CLImate Products (METACLIP) is to encode the metadata required to ensure the traceability and reproducibility of any kind of climate product (data files, plots, maps...), thus requiring a comprehensive framework to track the operations undertaken through often complex data workflows.
https://github.com/metaclip/vocabularies

# Objectives

Although data provenance is not a new concept and is potentially very valuable to track bugs and ensure the scientific integrity of data products, there are few popular implementations in the wild. One possible explanation is that it requires familiarity the provenance ontology and graph manipulation libraries, and coding the provenance logic can be time-consuming. Also, the mechanism to embed this provenance recording into typical scientific workflows is not obvious. As mentioned, existing software tracking provenance require scientists to modify their scripts to fit into their framework (e.g. creating special objects, or applying decorators to functions). 

Due to the special expertise and time required, it's unlikely that an individual scientist would invest time and energy recording provenance information from scratch. To become mainstream, provenance tracking has to be developed by specialists, and then turned on/off with a switch. That doesn't mean provenance should be hard-coded into library code however, as different users using the same software are likely to assign different meanings to the same operations. My guess is that libraries should have hooks to which thematic provenance libraries can attach. So for example, biologists and physicists using numpy could connect different provenance semantics to the same operations. 

## Roadmap

These are the very vague steps that I think are required to build a provenance tracking mechanism. 

- Create hooks within xarray that provide enough context information to build a provenance graph (function name, value of parameters)
- Write generic provenance templates that apply to most statements, e.g. such function from such library was called at that time with such parameters. 
- Write custom provenance template overriding the generic provenance template. 
- Build template matching system, so that calling a function triggers the provenance hook, with fetches the most appropriate provenance template and fills it. 
- aggregate the provenance graphs from a workflow into a provenance document. 


## Librairies to explore or manipulate graphs
- [RDFLib](https://github.com/RDFLib/rdflib)
- [prov](https://github.com/trungdong/prov)
- [OntoSpy](https://github.com/lambdamusic/Ontospy)
