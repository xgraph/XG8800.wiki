### Set the foreground color

`void setForegroundColor(uint16_t color)`

`void setForegroundColor(uint8_t R,uint8_t G,uint8_t B)`

`void setColor(uint16_t color)`

`void setColor(uint8_t R, uint8_t G, uint8_t B)`

* color: RGB565 foreground colors used for all drawing functions
* R: 8-bit RED
* G: 8-bit GREEN
* B: 8-bit BLUE

### Get the current foreground color

`uint16_t getColor(void)`

### Set the background color

`void setBackgroundColor(uint16_t color)`

`void setBackgroundColor(uint8_t R,uint8_t G,uint8_t B)`

* color: RGB565 background colors used for all drawing functions
* R: 8-bit RED
* G: 8-bit GREEN
* B: 8-bit BLUE

This will automatically switch off transparency.
If color == VGA_TRANSPARENT then transparency will be switched on.

### Get the current background color

`uint16_t getBackColor(void)`

### Set the transparent background color

`void setTransparentColor(uint16_t color)`

`void setTransparentColor(uint8_t R,uint8_t G,uint8_t B)`

* color: RGB565 transparent background color
* R: 8-bit RED
* G: 8-bit GREEN
* B: 8-bit BLUE

This will automatically switch transparency on.

### Set background, foreground and transparency color

`void setColor(uint16_t fcolor, uint16_t bcolor, bool bcolorTraspFlag)`

* fcolor: RGB565 foreground colors used for all drawing functions
* bcolor & bcolorTraspFlag = FALSE: RGB565 background colors used for all drawing functions
* bcolor & bcolorTraspFlag = TRUE: RGB565 transparent background color

### Set the text color and background color

`void XGLCD::setTextColor(uint16_t fcolor, uint16_t bcolor)`

* fcolor: RGB565 foreground color for text
* bcolor: RGB565 background color for text

This will automatically disable transparency.

### Set the text color with a transparent background

`void XGLCD::setTextColor(uint16_t fcolor)`

* fcolor: RGB565 foreground color for text

### Set the color depth

`void setColorBpp(uint8_t colors)`

* colors: 8: set 256 color depth
* colors: 16: set 64k color depth

The default for all XG8800 LCD is a 64k color depth. If layers are needed (RA8875 only), this is only possible with a 256 color depth due to the limited amount of display RAM and 800x600 resolution.

### Get the color depth

`uint8_t getColorBpp(void)`

Return the current color depth, either 8 or 16.

### Calculate a gradient color

`uint16_t gradient(uint8_t val)`

* val: (0 .. 127)
* return value: a spectrum starting at blue up to red based on val

### Interpolate two colors

`uint16_t colorInterpolation(uint16_t color1,uint16_t color2,uint16_t pos,uint16_t div)`

`uint16_t colorInterpolation(uint8_t r1,uint8_t g1,uint8_t b1,uint8_t r2,uint8_t g2,uint8_t b2,uint16_t pos,uint16_t div)`

* color1 / color 2: two base colors
* r1/g1/b1 / r2/g2/b2: two base colors
* div: number of divisions in between the two colors
* pos: the position between the two colors

