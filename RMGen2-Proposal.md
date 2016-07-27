##RMGen2 Proposal

### Philosophy
We want to make it easy to create unique and beautiful maps. With RMgen1, we have detailed control over the map, but it requires doing some heavy math and copy/pasting a lot of code. With RMgen2, we can quickly create maps, but many decisions are made for us. I think there's an opportunity to balance the two. Many RMgen1 functions can be re-used or re-factored and ported as RMgen2 functions. That leaves RMgen1 intact and all old maps functioning as originally intended. As the RMgen2 library grows, we can move old maps over to the new functions.

### Design
The idea behind RMgen 2 will be to maintain a minimal, human-readable API. Map source code should be easy to skim and understand without knowledge of the RMgen libraries. Maps should load quickly and have minimal copied code between maps. It should also be easy to create unique scenarios like a winding, sloped ramp, or a unique mix of starting units.

#### Proposed Objects
```
// Describes an x,y coordinate on the map
Point
  x, int
  y, int    // for some reason, in RMgen1, y is reserved as the rotation value and z is used as the y axis

// Describes all possible features of a map tile
Tile
  point, Point
  height, float
  texture, string
  class, string

// A collection of Points, used to define an area on the map
Area
  points, array of Point
  type, string             // optional, simple shapes like circle, square
  center, Point            // optional, but might be useful
  edge, array of Point     // optional, array of all points on the edge of the feature

// A collection of Tiles
Feature
  tiles, array of Tile

// Describes all possible feature of an object
Object
  point, Point
  rotation, float    // for some reason, in RMgen1, y is used as the rotation value
  player, int
  template, string

// A collection of objects
Group
  entities, array of Object
```

#### Proposed Functions
```
// find an area that meets certain conditions
// returns an Area, Error
find

// transforms a Feature. used to combine an area function (ex. createWindingPath) and transform it into a Bluff
// returns a Feature, Error
transform

// place one or more objects on the map
// returns Error
placeGroup

// place a terrain feature on the map
// returns Error
placeFeature
```