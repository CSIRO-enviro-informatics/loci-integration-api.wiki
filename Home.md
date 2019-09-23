Loc-I Integration API
=====================

This page documents discussion and design of a Loc-I Integration API

-   [0. Name](#Loc-IIntegrationAPI-0.Name)

-   [1. Goal/scope](#Loc-IIntegrationAPI-1.Goal/scope)

    -   [Primary purposes](#Loc-IIntegrationAPI-Primarypurposes)

    -   [Secondary purposes](#Loc-IIntegrationAPI-Secondarypurposes)

    -   [Future design goals](#Loc-IIntegrationAPI-Futuredesigngoals)

-   [2. User stories](#Loc-IIntegrationAPI-2.Userstories)

-   [3. Issues/concerns ](#Loc-IIntegrationAPI-3.Issues/concerns)

-   [4. API design and
    implementation](#Loc-IIntegrationAPI-4.APIdesignandimple)

    -   [What do we design and implement as the Integration
        API?](#Loc-IIntegrationAPI-Whatdowedesignandim)

        -   [Core Integration API
            endpoints](#Loc-IIntegrationAPI-CoreIntegrationAPIe)

        -   [Unclear if in Loc-I Integration
            API](#Loc-IIntegrationAPI-UnclearifinLoc-IInt)

    -   [How do we implement the Integration
        API?](#Loc-IIntegrationAPI-Howdoweimplementthe)

-   [Action items](#Loc-IIntegrationAPI-Actionitems)

-   [References](#Loc-IIntegrationAPI-References)

0. Name
-------

Loc-I Integration API

...

1. Goal/scope
-------------

Complement existing Loc-I [Technical
architecture](file:///C:\display\DIPAAnalyticHubs\Technical+architecture) (see
v2 component architecture) with the addition of a Loc-I Integration API
(preferably
[OpenAPIv3](https://github.com/OAI/OpenAPI-Specification/blob/master/versions/3.0.2.md))
for these purposes.

### Primary purposes

1.  Provide a uniform interface/standardise access to Loc-I cache
    resources for common operations (without needing to know SPARQL)

2.  Separate front-end/client-application-specific logic from query
    logic of common operations (Integration API interfacing with
    Application-specific APIs)

3.  Maintain a separation between API and backend implementations
    (changes in data models, triplestore/database implementations, load
    balancing, etc)

4.  Enable rapid development of new applications from reuse of query
    logic of common operations

### Secondary purposes

1.  Provide a platform to facilitate open-source development of
    additional APIs

2.  Cache common operations for performance

3.  Allow API deployment in separate cache configs

4.  ... (probably others)

### Future design goals

1.  Federated queries, queries across multiple caches

2. User stories
---------------

  -------------------------------------------------------------------------------------------------------------------------------------------
  **User story 1**   **lookup location**
  ------------------ ------------------------------------------------------------------------------------------------------------------------
  As a/an...         Enterprise data warehouse manager

  I want to...       a\) Find spatial identifier(s) for a location (geospatial feature) in my
                     database denoted by a (i) name (ii) text description (iii) lat/long,
                     DGGS, or GPS location
                     
                     b) Add location information for a new entry for an observation or data point based on some location description (text)

  so that...         I can ensure consistency across my data warehouse and provide opportunities to integrate with other data
  -------------------------------------------------------------------------------------------------------------------------------------------

  ---------------------------------------------------------------------------------------------------------------------------------------------------------
  **User story 2**   **correlate with other indexed locations**
  ------------------ --------------------------------------------------------------------------------------------------------------------------------------
  As a/an...         Spatial data analyst

  I want to...       a\) For a location (geospatial feature) in dataset A find which
                     location(s) (geospatial feature(s)) from dataset B are contained within
                     it 
                     
                     b\) map observations/data from one geography (Geofabric) to reporting
                     units in another geography (ASGS) (reapportionment)
                     
                     c\) For a location (geospatial feature), find related locations
                     (geospatial feature) within the dataset by some relationship (within,
                     contains, overlap)

  so that...         I can understand influences from other domains on the location (geospatial feature) I'm interested in and retrieve related locations
  ---------------------------------------------------------------------------------------------------------------------------------------------------------

3. Issues/concerns 
-------------------

1. What is deemed as common operations in the Integration API bucket?

2\. Communicating that the Integration API is a complement to the SPARQL
API - full power of Loc-I and the Linked Data features

4. API design and implementation
--------------------------------

### What do we design and implement as the Integration API?

#### Core Integration API endpoints

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  **Endpoints**                                      **User story**   **Priority**                           **HTTP**   **Parameters**                                  **Expected response**                                                                                                                        **Notes**
                                                                                                                                                                                                                                                                                                                     
                                                                      **(1 = highest priority, 3=lowest)**                                                                                                                                                                                                           
  -------------------------------------------------- ---------------- -------------------------------------- ---------- ----------------------------------------------- -------------------------------------------------------------------------------------------------------------------------------------------- --------------------------------------------------------------------------------------------------------------------------------------------------------------
  ~~https://api.loci.cat/v1/object/contains ~~       2                1                                      GET        uri={lociUri}                                   List of URIs denoting things that contains lociUri locationThing                                                                             Prefer 'location' rather than 'object' as it is consistent with the definition e.g. prov:Location
                                                                                                                                                                                                                                                                                                                     
  https://api.loci.cat/v1/location/contains                                                                             Areas='True'                                                                                                                                                                                 Prefer exclusive contains.
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        includePercentage='True'                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        ~~FullContainment='False'~~                                                                                                                                                                  
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        page={pagenum}                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        offset={offsetnum}                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        limit={num results}                                                                                                                                                                          

  ~~https://api.loci.cat/v1/object/overlaps~~        2                1                                      GET        uri={lociUri}                                   List of URIs denoting things that overlaps lociUri locationThing                                                                             For partial and full contains/withins 
                                                                                                                                                                                                                                                                                                                     
  https://api.loci.cat/v1/location/overlaps                                                                             Areas='True'                                                                                                                                                                                 
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        includePercentage='True'                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        FullContainment='False'                                                                                                                                                                      
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        page={pagenum}                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        offset={offsetnum}                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        limit={num results}                                                                                                                                                                          

  ~~https://api.loci.cat/v1/objects/within~~         2                1                                      GET        uri={lociUri}                                   List of URIs denoting things that are within lociUri locationThing                                                                           Prefer exclusive within.
                                                                                                                                                                                                                                                                                                                     
  https://api.loci.cat/v1/location/within                                                                               Areas='True'                                                                                                                                                                                 
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        includePercentage='True'                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        page={pagenum}                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        offset={offsetnum}                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        limit={num results}                                                                                                                                                                          

  ~~https://api.loci.cat/v1/object~~                 2                1                                      GET        uri={lociUri}                                   Description of the ~~object~~ resource denoted by the lociUri. This could be an instance of (geo:Feature or prov:Location) or loci:Linkset   Describe query to the triple store
                                                                                                                                                                                                                                                                                                                     
  https://api.loci.cat/v1/resource                                                                                                                                                                                                                                                                                   

  https://api.loci.cat/v1/locations                                   ?                                      GET        page={pagenum}                                  List of URIs denoting things that are of type geo:Feature or prov:Location                                                                   Might be an easy endpoint to implement
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        offset={offsetnum}                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        limit={num results}                                                                                                                                                                          

  https://api.loci.cat/v1/linksets                                    ?                                      GET        page={pagenum}                                  List of URIs denoting things that are of type loci:Linkset                                                                                   Might be an easy endpoint to implement
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        offset={offsetnum}                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        limit={num results}                                                                                                                                                                          

  https://api.loci.cat/v1/datasets                                    ?                                      GET        page={pagenum}                                  List of URIs denoting things that are of type loci:Dataset                                                                                   Might be an easy endpoint to implement
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        offset={offsetnum}                                                                                                                                                                           
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        limit={num results}                                                                                                                                                                          

  ~~https://api.loci.cat/v1/object/find-by-name~~    1                2                                      GET        name={query text}                               Query by text (multiple fields) for a location (geospatial feature)                                                                          **Option 1.** Could implement this as a sparql regex query if harmonised to prefLabels for all names. Requires work to harmonise how labels are represented.
                                                                                                                                                                                                                                                                                                                     
  https://api.loci.cat/v1/location/find-by-name                                                                         dataset={dataset name, e.g. asgs2016}                                                                                                                                                        **Option 2.** Implement this as a sparql regex query on the multiple text label fields. Hackish option to option-1. 
                                                                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                                                                     **Option 3.** Else, might need to think about indexing this elsewhere e.g. elasticsearch.

  ~~https://api.loci.cat/v1/object/find-by-point~~   1                3                                      GET        lat={lat}                                       Query by point for a location (geospatial feature)                                                                                           Handy but might require a spatial db engine to return answers
                                                                                                                                                                                                                                                                                                                     
  https://api.loci.cat/v1/location/find-by-point                                                                        long={long}                                                                                                                                                                                  
                                                                                                                                                                                                                                                                                                                     
                                                                                                                        filter={dataset name eg. asgs2016} (optional)                                                                                                                                                

  https://api.loci.cat/v1/location/find-by-polygon   1                4                                      GET        polygon={p}                                     Query by polygon for a location (geospatial feature)                                                                                         Handy but might require a spatial db engine to return answers
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

#### Unclear if in Loc-I Integration API

  ------------------------------------------------------------------------------------------------------------------------------------
  **Endpoints**                                **HTTP**   **Parameters**       **Expected response**
  -------------------------------------------- ---------- -------------------- -------------------------------------------------------
  https://api.loci.cat/v1/object/reapportion   GET        from={lociUri}       Value with the answer of the reapportionment function
                                                                               
                                                          to={lociUri}         
                                                                               
                                                          value={some value}   

  https://api.loci.cat/v1/sparql                                               
  ------------------------------------------------------------------------------------------------------------------------------------

### How do we implement the Integration API?

Since GA and CSIRO teams are familiar with Python, first cut choose a
Python implementation. Something that can help automate generation of a
swagger doc/api for things implemented in the Integration API.

Action items
------------

-   [Leighton, Ben (L&W, Clayton)](file:///C:\display\~lei053) to
    coordinate the team ([Sommer, Ashley (L&W,
    Dutton Park)](file:///C:\display\~som05d) [Cox, Simon
    (L&W, Clayton)](file:///C:\display\~cox075) [Seaton, Shane (L&W,
    Black Mountain)](file:///C:\display\~sea066) ) to work on v1
    development and testing of loci integration API and refactoring of
    appropriate bits of excelerator/iderdown.  

References
----------

1.  **Loci journey
    maps **<https://drive.google.com/drive/folders/1Hg19o5X92d173AkFg3vVhe5dp5Xd_Nuv>

2.  **AbnLookup **<https://abr.business.gov.au/Tools/AbnLookup>

    1.  <https://abr.business.gov.au/Search/ResultsActive?SearchText=farm>

    2.  <https://abr.business.gov.au/Search/ResultsActive?SearchText=water>

3.  **Anzsic code
    lookup **<https://www.ato.gov.au/Calculators-and-tools/Business-industry-code-tool/AnzsicCoder.aspx>

    1.  e.g. <https://www.ato.gov.au/Calculators-and-tools/Business-industry-code-tool/AnzsicCoder.aspx?s=fish>


