##RMGen2 Proposal

### Philosophy
We want to make it easy to create unique and beautiful maps. With RMgen1, we have detailed control over the map, but it requires doing some heavy math and copy/pasting a lot of code. With RMgen2, we can quickly create maps, but many decisions are made for us. I think there's an opportunity to balance the two. Many RMgen1 functions can be re-used or re-factored and ported as RMgen2 functions. That leaves RMgen1 intact and all old maps functioning as originally intended. As the RMgen2 library grows, we can move old maps over to the new library.

### Design
The idea behind RMgen 2 will be to maintain a minimal, human-readable API. Map source code should be easy to skim and understand without knowledge of the RMgen libraries. Maps should load quickly and have minimal copied code between maps. It should also be easy to create unique elements like a winding, sloped ramp or a realistic looking river delta. RMgen2 should also create more biomes/variations with some of the many unused textures in Atlas.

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

// A collection of Points, used to define an area on the map or a list of locations
Area
  points, array of Point
  type, string             // optional, simple shapes like circle, square
  center, Point            // optional, but might be useful
  edge, array of Point     // optional, array of all points on the edge of the feature

// A collection of Tiles used to render a terrain feature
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
// find an area that meets certain conditions, used for finding areas to place terrain or objects
// returns an Area, Error
find

// move helps find a new point given a direction and map-scaled distance
move

// transforms a Feature. used to combine an area function (ex. createWindingPath) and transform it (ex. into a Bluff)
// returns a Feature, Error
transform

// place one or more objects on the map
// returns Error
placeGroup

// place a terrain feature on the map
// returns Error
placeFeature
```

The library will have many other functions like:
makeReflection // takes a terrain features and create a mirror image of it
makeVariety // takes a number of entities like trees and create a random group
makeRiver // similar to RMgen1's function, but an option for recursive splitting

And other functions, like the Stronghold, Line, Random placement functions will instead return x,y coordinates on the map, rather than trying to do too many things at once.

Functions should fall under a few categories:
- returns a set of Points
- returns a set of Objects
- returns a terrain Feature

This will keep the code re-usable even for advanced terrain generation.

### Example Pseudo-Code
```
let playerPositions = getStartingLocations("stronghold");
let startingUnits = createGroup({"heroes": 3, "infantry": 15, "women": 2});
// create some custom starting units and have placePlayers call the bigArmyPlacer function to override the default starting unit placement function
placePlayers(playerPositions, startingUnits, bigArmyPlacer);

// create some dramatic terrain
let bluffLocation = move({"start": playerPositions[0], "direction": angleToCenter(), "distance": 10);
var bluff = makeBluff({"center": bluffLocation, "slopeDirection": angleToCenter(), "height": 50, "size": 25);

for (let x = 0; x < playerPositions.length; ++x)
{
  placeFeature(bluff);
  bluff = makeReflection({"feature": bluff, "angle": PI / playerPositions.length});
}

placeFeature(bluff);
```