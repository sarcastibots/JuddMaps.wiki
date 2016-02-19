This project is a continuation/expansion of JuddMan's Multilayered Map Editor

### Features As of 1.01
    3 graphics layers
    GIF, PNG, JPG images are used as tiles
    Zoom in or out
    Scroll by dragging with right mouse button
    Adjust hue, saturation, and RGB levels to give seasonal, or night time looks to the scene.
    Undo/Redo
    Resizeable map on the fly
    32x32 grid
    Maps save as simple text files with numbers - easy to parse.
    Easy to make tile sets - Just drop the image files you want onto the tileset pane.
    Transparent GIF, translucent PNG supported, hardware accelerated on Java 1.6.10 and higher

### Links
The original development page where most of this information came from
https://sites.google.com/site/juddman/

Judd's last stable jar file
https://sites.google.com/site/juddman/Home/MapEdit-1.0.1.jar?attredirects=0

Judd's Tile Set
https://sites.google.com/site/juddman/Home/tiles.zip?attredirects=0

### Our goals
* Add support for additional, ideally arbitrary, number of layers (we need 5-6 for an RPG we're planning so at least that many).
* Add a Layer.Type property to layers and tiles this will keep the ground layer from getting filled with sprites, and sprite layers from getting filled with ground tiles.
* Support additional save formats.
* Rework the undo and redo operations by using an action\command pattern this would reduce memory requirements for larger maps.