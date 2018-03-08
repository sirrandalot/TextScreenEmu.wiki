Screen is a class which extends JPanel and overrides its PaintComponent method in order to draw a scaled BufferedImage. (The BufferedImages used are private, so you only have to worry about placing "Tiles").  
  
## Attributes:
#### `final int imageScale`
- How much the image is scaled in order to display it

#### `final int numTilesX`
- The horizontal number of tiles on the screen.

#### `final int numTilesY`
- The vertical number of tiles on the screen.

#### `Tileset tileset`
- The Tileset to use.

#### `Palette palette`
- The palette to use.

## Constructor: