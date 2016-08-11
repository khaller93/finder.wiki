In order to handle a larger amount of linked data a comprehensive and consistence strategy for managing it is inevitable. This includes the naming of resources, the naming of graphs, strategy for storing, interlinking and cleansing.

# Design decisions

## Resource identifier
Resources are identified uniquely by HTTP URIs that serve a human- and a machine-readable description of the corresponding resource. The different formats can be requested by using the mechanism of content negotiation.



### URI design
The **base** URI is `http://lod.tuwien.ac.at/`. The machine-readable description can be found at the URL `base/:id` and is at the same time the unique identifier for the resource.The human-readable page of the resource can be found at`base/page/:id`. The **id** is a path that identifies the desired resource uniquely.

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

### Resolving strategy
As mentioned above resources are uniquely identified by URIs of the form `base/:id` that are consequently used by the resolving process to get the description of the corresponding resource. The desired content type of the description can be specified in the HTTP header. This is a quite useful tool of HTTP called content negotiation. The following table maps the format to the content type of HTTP.

| Format type | Readable for | Content type (HTTP header) |
|  ----------- | ------------ | ------------ 
| HTML | human | text/html |
| RDF | machine | application/rdf+xml |
| Turtle | machine | text/turtle |
| JSON-LD | machine | application/json |  

For web browsers _text/html_ is the default content type. 

If the client wants to see a machine-readable description, the server simply returns the description in the desired format (RDF/XML,JSON-LD, Turtle). Otherwise if the client wants to see the HTML page of the resource, the server redirects the client to the corresponding URI (`base/page/:id`) and then the corresponding HTML page is returned. As a result an additional HTTP request is required for clients functioning as a HTML browser. This approach is called **303 URIs** by [cooluris](https://www.w3.org/TR/cooluris/). The mechanism is visualized in the following graphic.

[[https://github.com/outofbits/finder-wiki/blob/master/resource_resolving_strategy.png]]

## Graphs
