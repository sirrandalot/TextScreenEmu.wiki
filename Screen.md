Screen is a class which extends JPanel and overrides its PaintComponent method in order to draw a scaled BufferedImage. (The BufferedImages used are private, so you only have to worry about placing "Tiles").  

***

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

***

## Constructor:
#### `Screen(int numTx, int numTy, int scale, Tileset t, Palette p)`
- Takes the horizontal and vertical number of tiles, the image scale, a Tileset and a Palette.

***

## Methods:
#### `void clearScreen()`

#### `boolean setForegroundColour(int index)`

#### `boolean setBackgroundColour(int index)`

#### `boolean[2] setColour(int indexBackground, int indexForeground)`

#### `boolean drawTile(int x, int y, int tile)`

#### `void drawTileset(boolean flat)`

#### `void drawPalette(boolean flat)`