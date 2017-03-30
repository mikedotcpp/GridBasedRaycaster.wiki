This document explains the layout of the JSON map files used by GridBasedRaycaster (GBR) projects. This map format is text-based and not a complete specification at this time.

# Overview
The GBR map format uses [Universal Wolfenstein Map Format (UWMF)](http://maniacsvault.net/ecwolf/wiki/Universal_Wolfenstein_Map_Format) as inspiration. It shouldn't be *too* difficult to write a conversion script for those interested in making use of map layouts from UWMF maps. 

Maps are composed of arrays that represent PLANE data. It helps to think of the PLANES as individual layers in a tilemap. Each PLANE has a height component which is interpreted by the engine as it's Y-value in the world. Each number in the PLANE array is an index into the TILES array. TILES represent anything that can be visible in the world: walls, actors, pickups, etc. TILE data can optionally specify the 6 sides of a cube, each with a different texture, and 2 more optional textures that are placed at the center of the TILE spanning North-South or East-West. 

The BEHAVIOR system is a first attempt at giving map-makers the ability to specify how players will interact with the world entities. It is incomplete and considered experimental at this time.

# Notes
* I find that using Google Sheets for now makes mapping larger areas less challenging. [Tiled](http://www.mapeditor.org/) support is planned.
* The origin of a map PLANE is considered the lower-right (1,0) of the grid space. 
* This format is far from final and will change over time. As such you may encounter some annoying inconsistencies.

# Properties
The following table lists properties that apply to the current map only. Note that you may specify a different width/height but it is strongly recommended to keep map dimensions uniform.

Property | Type | Required/Optional | Description | Version
---------|------|-------------|-------------|--------
path | String | Optional | Tells the system what path to load when searching for resources. | 0.9.0
name | String | Optional | A name for the map, not used by any of the rendering code. | 0.9.0
tileSize | Integer | **Required** | Specifies the width/height of each rendered tile face. | 0.9.0
width | Integer | **Required** | The width of the map, in tiles. | 0.9.0
height | Integer | **Required** | The height of the map, in tiles. | 0.9.0
useRealtimeLighting | Boolean | **Required** | TRUE=The GBR renders cubes using BatchedMeshes. FALSE=The GBR renders cubes using Sprites. | 0.9.0
spritesheets | Array | **Required** | String names of the spritesheet PNG/PLIST files used (without extension). Assumes the name of the PLIST is the same as the PNG. | 0.9.0
version | String | **Required** | Identifies what version of the map format is being used. | 0.9.0

# Tiles
This array holds TILE objects which are what the GBR uses to construct BLOCKS. As of this writing, it only supports creating cubes in either the sprite-based method or mesh-based method. *Note*: realtime lighting is only compatible with mesh-based blocks. 


Property | Type | Required/Optional | Sprite/Mesh | Description | Version
---------|------|-------------------|-------------|-------------|--------
textureNorth | String | Optional | Both | The diffuse texture to use for the NORTH face of a cube. | 0.9.0
normalNorth | String | Optional | **Mesh** | The normal map texture to use for the NORTH face of a cube. | 0.9.0
textureSouth | String | Optional | Both | The diffuse texture to use for the SOUTH face of a cube. | 0.9.0
normalSouth | String | Optional | **Mesh** | The normal map texture to use for the SOUTH face of a cube. | 0.9.0
textureEast | String | Optional | Both | The diffuse texture to use for the EAST face of a cube. | 0.9.0
normalEast | String | Optional | **Mesh** | The normal map texture to use for the EAST face of a cube. | 0.9.0
textureWest | String | Optional | Both | The diffuse texture to use for the WEST face of a cube. | 0.9.0
normalWest | String | Optional | **Mesh** | The normal map texture to use for the WEST face of a cube. | 0.9.0
textureCeiling | String | Optional | Both | The diffuse texture to use for the TOP face of a cube. | 0.9.0
normalCeiling | String | Optional | **Mesh** | The normal map texture to use for the TOP face of a cube. | 0.9.0
textureFloor | String | Optional | Both | The diffuse texture to use for the BOTTOM face of a cube. | 0.9.0
normalFloor | String | Optional | **Mesh** | The normal map texture to use for the BOTTOM face of a cube. | 0.9.0
textureCenterSpanNS | String | Optional | **Sprite** | This texture is placed at the center of the cube and spans the NORTH/SOUTH direction. | 0.9.0
textureCenterSpanEW | String | Optional | **Sprite** | This texture is placed at the center of the cube and spans the EAST/WEST direction. | 0.9.0
billboardTexture | String | Optional | **Sprite** | Specifies the texture used to create a billboard that is placed in the center of the block. | 0.9.0
textureAll | String | Optional | Both | Use the same diffuse texture for all 6 sides of a cube. | 0.9.0
normalAll | String | Optional | **Mesh** | Use the same normal map texture for all 6 sides of a cube. | 0.9.0
vertexShader | String | Optional | **Mesh** | Specifies the name of the vertex shader to use. | 0.9.0
fragmentShader | String | Optional | **Mesh** | Specifies the name of the fragment shader to use. | 0.9.0
tag | Integer | **Required** | Both | An index into the BEHAVIOR array. | 0.9.0
comment | String | Optional | Both | Ignored by the engine. | 0.9.0

# Planes
You can think of planes like layers in a tilemap. This is an array of PLANE objects which the GBR uses to generate blocks to be rendered.

Property | Type | Description | Version
---------|------|-------------|--------
height | Integer | A parameter that determines the Y-value of this layer when being rendered. | 0.9.0
map | Array | Represents the map data. Each integer is an index into the TILES array. 0 is reserved for an implicit "empty" tile. | 0.9.0
comment | String | Ignored by the engine. | 0.9.0

# Actors (Under Development)
Any objects that can move and interact with the world and the player. In fact, the player is (so far) the only supported ACTOR at this time. This object is required for every map. Choose a layer height as the player's y-value to place them on that layer. Set the x and z-values according to the row and column of the desired PLANE, remembering to take coordinates from the bottom right of the PLANE map.

Property | Type | Description | Version
---------|------|-------------|--------
type | String | Describes the type of Actor being defined. | 0.9.0
x | Integer | Specifies the column of the desired PLANE you would like to place the player. Value is relative from the bottom-right of the PLANE map (origin). | 0.9.0
y | Integer | Specifies the y-value or height that the player appears in the world. Most often will copy the HEIGHT parameter from the desired PLANE. | 0.9.0
z | Integer | Specifies the row of the desired PLANE you would like to place the player. This value is relative from the bottom-right of the PLANE map (origin).
yaw | Float | The initial rotation, in degrees, about the y-axis of the player's camera. | 0.9.0
comment | String | Ignored by the engine. | 0.9.0

# Behaviors (Under Development)
Allow for custom actions to occur when one of two events happens: the player has entered a tile and/or the player has exited a tile. This simple idea can be used to help create a more interactive world. Examples of usage would be for restricting player movement (for walls/objects), picking up items, activating doors, etc.

Note that BEHAVIORS must be added in code in the exact order that they appear in the map file, otherwise your BEHAVIORS will get mapped to unexpected TILES. 