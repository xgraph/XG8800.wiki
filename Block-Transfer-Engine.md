### Block moving

The RA8875 (5.0" and 9.0" XG8800) has a block transfer engine which can be used to move blocks of video memory.

`void BTE_move(int16_t SourceX, int16_t SourceY, int16_t Width, int16_t Height, int16_t DestX, int16_t DestY, uint8_t SourceLayer, uint8_t DestLayer,bool Transparent, uint8_t ROP, bool Monochrome, bool ReverseDir)'

* move a rectangular block from any area of the memory (eg. layer 1) to any other (eg layer 2)
* move with transparency - note THE TRANSPARENT COLOUR IS THE TEXT FOREGROUND COLOUR

* ReverseDir: for moving overlapping areas - may need to use reverse to prevent it double-copying the overlapping area (this option not available with transparency or monochrome)
* ROP is Raster Operation. Usually use RA8875_ROP_SOURCE but a few others are defined.
Defaults to current layer if not given or layer is zero.
Monochrome uses the colour-expansion mode: the input is a bit map which is then converted to the current foreground and background colours, transparent background is optional
Monochrome data is assumed to be linear, originally written to the screen memory in 16-bit chunks with drawPixels().
Monochrome mode uses the ROP to define the offset of the first image bit within the first byte. This also depends on the width of the block you are trying to display.
Monochrome skips 16-bit words in the input pattern - see the example for more explanation and a trick to interleave 2 characters in the space of one.

This function returns immediately but the actual transfer can take some time
Caller should check the busy status before issuing any more RS8875 commands.

Basic usage:
* BTE_Move(SourceX, SourceY, Width, Height, DestX, DestY) = copy something visible on the current layer
* BTE_Move(SourceX, SourceY, Width, Height, DestX, DestY, 2) = copy something from layer 2 to the current layer
* BTE_Move(SourceX, SourceY, Width, Height, DestX, DestY, 2, 1, true) = copy from layer 2 to layer 1, with the transparency option
* BTE_Move(SourceX, SourceY, Width, Height, DestX, DestY, 0, 0, true, RA8875_BTEROP_ADD) = copy on the current layer, using transparency and the ADD/brighter operation 
* BTE_Move(SourceX, SourceY, Width, Height, DestX, DestY, 0, 0, false, RA8875_BTEROP_SOURCE, false, true) = copy on the current layer using the reverse direction option for overlapping areas
