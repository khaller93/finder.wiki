In order to handle a larger amount of linked data a comprehensive and consistence strategy for managing it is inevitable. This includes the naming of resources, the naming of graphs, strategy for storing, interlinking and cleansing.

# Design decisions

## URI
Resources are identified uniquely by HTTP URIs that serve a human- and a machine-readable description of the corresponding resource. The different formats can be requested by using the mechanism of content negotiation.

| Format type | Readable for | Content type (HTTP header) |
|  ----------- | ------------ | ------------ 
| HTML | human | text/html |
| RDF | machine | application/rdf+xml |
| Turtle | machine | text/turtle |
| JSON-LD | machine | application/json |  

For web browsers _text/html_ is the default content type. 

## Graphs
