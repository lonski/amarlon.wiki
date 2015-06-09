Map defines a single screen in game. At the momment only predefined maps are available. Map containe array of actors, which are present on the map.

## Class diagram
<p align="center">
<a href="http://lonski.pl/img/amarlon/map_structure.png" target="_blank"><img src="http://lonski.pl/img/amarlon/map_structure.png" width="500"></a></p>

## TCODMap
This map is used for calculating field of view and path finding algorithms. TCODMap is configured by setProperties method. This methos defines if a tile is walkable or transparent. It is done when tiles are loaded.

## Tiles and TileDB
Tiles are small structures, which defines how to draw it on screen and describes how the tile behave. Base tile data is held in TileDB. TileDB loads and parses xml file ([example file](https://github.com/lonski/amarlon/blob/master/resources/data/tiles.xml)).

## MapGateway
This object loads maps from an xml file and storres it in some container. It can return Map pointer of specific MapId enum, or write map into file.
