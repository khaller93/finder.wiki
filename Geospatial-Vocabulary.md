In this chapter geospatial vocabularies are outlined.

# List of vocabularies

## WGS84 
([_**source**_](https://www.w3.org/2003/01/geo/wgs84_pos)) Shortcut: **geo** 

WGS84 is a basic vocabulary published by W3C to represent latitude, longitude and altitude information in the geodetic reference datum WGS84. It has a class for anything with spatial extent called `SpatialThing`. Spatial thing has one specified subclass called `point`.

[[https://github.com/outofbits/finder-wiki/blob/master/vocabulary/wgs84.png]]

The advantage of this vocabulary is that it is lightweight, but on the other side it is not suitable for describing more complex spatial data that is going beyond describing a simple point / spatial thing.

## schema.org
([_**source**_](http://www.w3.org/2012/pyRdfa/extract?uri=http%3A%2F%2Fschema.org%2Fdocs%2Fschema_org_rdfa.html&format=n3)) Shortcut: **schema**

Schema is a vocabulary initiated by major search engines Google, Yahoo, and Bing among others. The vocabulary itself is a collaborative, community-driven effort and is intended to be used for enriching websites with semantics so that the experience of certain services like search engines can be enhanced (because the content can be better understood with semantic annotations).

## NeoGeo Geometry Ontology
([_**source**_](http://geovocab.org/geometry)) Shortcut: **geom**


# Use cases

## LinkedGeoData
LinkedGeoData ([link](http://linkedgeodata.org/About)) is a project for providing spatial data collected by the community of OpenStreetMaps ([link](https://www.openstreetmap.org/)) as Linked Open Data. The vocabulary of LinkedGeoData uses the property `geos:asWTK` to represent ways, buildings and other spatial entities in this format as well as the property `geom:geometry` for pointing to a geometrical representation `geom:Geometry` of a certain feature.
