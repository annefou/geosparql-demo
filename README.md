# geosparql-demo
Display on a map nanopublicatons found from geoSPARQL query


👉 [annefou.github.io/geosparql-demo/](https://annefou.github.io/geosparql-demo/)

# Interactive Geolocation Nanopublications Map

## Visualizing Scientific Research Geography

This interactive map demonstrates how nanopublications can capture and visualize the geographical context of scientific research. Each marker or polygon on the map represents a location mentioned in a research paper, documented with evidence and provenance.

## Key Features

### 📍 **Geographical Coverage**
- **Point markers** for specific locations (cities, sampling sites, research stations)
- **Polygon areas** for regional studies (countries, biogeographical zones)
- **Color coding**: Blue for single nanopublications, red for multiple studies at the same location

### 📖 **Rich Metadata**
Each location includes:
- **Quotation**: Exact text from the paper supporting the geographical claim
- **Context**: Explanation of how the quotation supports the geographical conclusion
- **Links**: Direct access to both the nanopublication and the original paper
- **Creator attribution**: ORCID profile of the person who created the nanopublication

### 🔄 **Interactive Navigation**
- Click any marker or polygon to view details
- For locations with multiple nanopublications, use **Previous/Next buttons** to browse through all entries
- Auto-zoom to show all locations on initial load

## How It Works

The map uses **nanopublications** to capture structured geographical information from research papers:

1. **Researchers identify** geographical locations mentioned in papers
2. **Extract evidence** through direct quotations from the text
3. **Add geometry** using Well-Known Text (WKT) format for points, polygons, or lines
4. **Publish as nanopublication** with full provenance and attribution
5. **Query and visualize** using SPARQL queries and interactive maps

## SPARQL Query

```
PREFIX np: <http://www.nanopub.org/nschema#>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX geo: <http://www.opengis.net/ont/geosparql#>
PREFIX dcat: <http://www.w3.org/ns/dcat#>
PREFIX cito: <http://purl.org/spar/cito/>
PREFIX prov: <http://www.w3.org/ns/prov#>

# Comprehensive query to get all location information with provenance
SELECT DISTINCT 
  ?nanopub 
  ?paper 
  ?location 
  ?location_label 
  ?wkt 
  ?bbox 
  ?quotation 
  ?quotation_end
  ?comment 
  ?creator
WHERE {
  # Find the nanopublication
  ?nanopub a np:Nanopublication ;
           np:hasAssertion ?assertion ;
           np:hasProvenance ?provenance .
  
  # Get creator from provenance graph
  GRAPH ?provenance {
    ?assertion prov:wasAttributedTo ?creator .
  }
  
  # Within the assertion graph, find all location details
  GRAPH ?assertion {
    # Find papers that have spatial coverage
    ?paper dct:spatial ?location .
    
    # Get the location details
    ?location a geo:Feature ;
              rdfs:label ?location_label .
    
    # Get quotation supporting the geographical claim
    ?paper cito:hasQuotedText ?quotation .
    
    # Optional: Get end of quotation for longer passages
    OPTIONAL {
      ?paper cito:hasQuotedTextEnd ?quotation_end .
    }
    
    # Get explanation of how quotation supports the conclusion
    ?paper rdfs:comment ?comment .
    
    # Optional: Get WKT geometry representation
    OPTIONAL {
      ?location geo:hasGeometry ?geometry .
      ?geometry geo:asWKT ?wkt .
    }
    
    # Optional: Get bounding box
    OPTIONAL {
      ?location dcat:bbox ?bbox .
    }
  }
}
ORDER BY ?paper ?location_label
```

## Visualisation

<img width="993" height="679" alt="Image" src="https://github.com/user-attachments/assets/65d80370-e028-4491-8ec1-f0c23eee4313" />

