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

#### `final static int TRANSPARENT`
- When the background is set to this value, a tile will be drawn using the background colour that was most recently drawn at that position.
***

## Constructor:
#### `Screen(int numTx, int numTy, int scale, Tileset t, Palette p)`
- Takes the horizontal and vertical number of tiles, the image scale, a Tileset and a Palette.

***

## Methods:
#### `boolean clearScreen()`
- Colours the entire screen with the background colour.
- If the background colour is `TRANSPARENT` then this will return false and the screen will not be cleared.

#### `boolean setForegroundColour(int index)`
- Sets the foreground colour.
- Returns true if the colour was set successfully, false otherwise

#### `boolean setBackgroundColour(int index)`
- Sets the background colour.
- Returns true if the colour was set successfully, false otherwise

#### `boolean[2] setColour(int indexBackground, int indexForeground)`
- Sets the foreground and background colour.
- Returns true if the colour was set successfully, false otherwise (for both colours)

#### `boolean drawTile(int x, int y, int tile)`
- Draws a tile at a position. A `char` can be provided in the place of an tile `int` without any problem and which a standard ASCII tileset loaded `drawTile(x, y, 'f')` for example will draw an actual "f" on the screen.
- Returns true if the tile was drawn, false if it was out of bounds.

#### `boolean drawRandomTile(int x, int y, long seed)`
- Draws a (seeded) random tile at a position.
- Returns true if the tile was drawn, false if it was out of bounds.

#### `void drawString(int x, int y, String s, boolean wrapX, boolean wrapOnSpace)`
- Draws a string starting at a given position. The string will be "correct" as long as the Tileset being used holds standard ASCII values.
- `wrapX` wraps the string horizontally and `wrapOnSpace` will attempt to wrap the string on spaces (' ')

#### `void drawTileset(boolean flat)`
- Draws the current Tileset.
- If flat is true, it wraps at the screen width, otherwise it wraps at 16.
  
#### `void drawPalette(boolean flat)`
- Draws the current Palette.
- If flat is true, it wraps at the screen width, otherwise it wraps at 16.