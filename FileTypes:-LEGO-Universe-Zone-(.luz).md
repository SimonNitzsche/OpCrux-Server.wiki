A map in LEGO Universe is defined by a specific binary-based file format, called the LEGO Universe Zone. This file contains information like the Zone ID, Spawn Position, Scene Data, Terrain Data and Transition Information. To easily get this information, the class `LUZone` was created. This class reads a `.luz` file and automatically populates it's properties.

### Structures
* `ZoneString`
  * Comment: Used on `LUZone`, to easily read string values.
* `ZoneWString`
  * Comment: Used on `LUZone`, to easily read wstring values.
* `SceneData`
  * `ZoneString` fileName - The FileName with the Scene Information.
  * `uint32_t*` sceneID - The ID of this Scene.
  * `uint32_t*` isAudioScene - Weather this scene contains audio.
  * `ZoneString` sceneName - The name.
* `TerrainInfo`
  * `ZoneString` fileName - Path to a `.raw` file that contains terrain data for this zone.
  * `ZoneString` name - The Name of this Terrain.
  * `ZoneString` description - Description of the Terrain.
* `SceneTransitionPoint`
  * `uint64_t` sceneID - The ID this point is assigned to.
  * `Vector3` position - The Position of the Transition Point.
* `SceneTransition`
  * `ZoneString` transitionName - The Name of this Transition.
  * `std::vector<SceneTransitionPoint*>` points - the Points that this Transition Occurs.

## LUZone
### Constructors
* `const std::string&`
  * Constructs a LUZone with the provided filepath. (Will read from file and populate information)