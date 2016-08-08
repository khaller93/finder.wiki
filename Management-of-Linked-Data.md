In order to handle a larger amount of linked data a comprehensive and consistence strategy for managing it is inevitable. This includes the naming of resources, the naming of graphs, strategy for storing, interlinking and cleansing.

# Design decisions

## Resource identifier
Resources are identified uniquely by HTTP URIs that serve a human- and a machine-readable description of the corresponding resource. The different formats can be requested by using the mechanism of content negotiation.

| Format type | Readable for | Content type (HTTP header) |
|  ----------- | ------------ | ------------ 
| HTML | human | text/html |
| RDF | machine | application/rdf+xml |
| Turtle | machine | text/turtle |
| JSON-LD | machine | application/json |  

For web browsers _text/html_ is the default content type. 

### URI design
The **base** URI is `http://lod.tuwien.ac.at/`. The machine-readable description can be found at the URL `base/:id` and the human-readable page of the resource can be found at`base/page/:id`. The **id** is a path that identifies the desired resource uniquely.

#### Facility

| URI | Description |
| ---- | ---- |
| base/facility/building| Gets a list of all buildings and their description |
| base/facility/buildingtract/:buildingtractId | Gets the description of the building tract with the given id |
| base/facility/floor | Gets a list of all floors and their description |
| base/facility/floor/:floorId | Gets the description of the floor with the given id |
| base/facility/building/:buildingid/floor | Gets a list of all floors of the building with the given id |
| base/facility/room | Gets a list of all rooms and their description |
| base/facility/room/:roomId | Gets the description of the room with the given id |
| base/facility/floor/:floorId/room | Gets a list of all rooms on the floor with the given id |
| base/facility/building/:buildingId/room | Gets a list of all rooms in the building with given id |


## Graphs
