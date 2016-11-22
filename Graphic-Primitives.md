The format of the color parameter depends on the chosen color depth. Default a 64k color map is used and the color parameter must be RGB565 formatted. When a 256 color map is chosen the RGB332 format must be used.

The 0,0 coordinate is located in the left-upper corner of the LCD. All coordinates start from 0 and the maximum value is either the display width - 1 or the display height - 1.

### Draw a single pixel

Draws a single Pixel of 'color' at coordinates 'x,y'

`void drawPixel(int16_t x, int16_t y, uint16_t color)`

`void drawPixel(int16_t x, int16_t y)`

* x: horizontal position (0 -> MAX_WIDTH-1)
* y: vertical position (0 -> MAX_HEIGHT-1)
* color: RGB565 or RGB332 or active color

### Draw a series of pixels

Draw a series of pixels with the pixel colors stored in an array. The first pixel is drawn at coordinate 'x,y'.

`void drawPixels(uint16_t p[], uint16_t count, int16_t x, int16_t y)`

* p: array which contains the colors of the subsequent pixels, either in RGB565 (65k color configuration) or RGB232 (256 color configuration)
* count: number of pixels in the array
* x: horizontal position (0 -> MAX_WIDTH-1)
* y: vertical position (0 -> MAX_HEIGHT-1)

### Get a pixel color

Returns the color of the pixel at coordinate 'x,y' in RGB565 or RGB332 format.

`uint16_t getPixel(int16_t x, int16_t y)`

* x: horizontal position (0 -> MAX_WIDTH-1)
* y: vertical position (0 -> MAX_HEIGHT-1)

### Draw a line

Draws a line between two coordinates in 'color'

`void drawLine(int16_t x0, int16_t y0, int16_t x1, int16_t y1, uint16_t color)`

`void drawLine(int16_t x0, int16_t y0, int16_t x1, int16_t y1)`

* x0: first coordinate horizontal position (0 -> MAX_WIDTH-1)
* y0: first coordinate vertical position (0 -> MAX_HEIGHT-1)
* x1: second coordinate horizontal position (0 -> MAX_WIDTH-1)
* y1: second coordinate vertical position (0 -> MAX_HEIGHT-1)
* color: RGB565 or RGB332 or active color

Mind the number of pixels drawn because this function draws from point x0/y0 up until point x1/y1. For example drawLine(0,0,2,0,COLOR_RED); will draw a 3 pixel long line.

### Draw a line based on an angle and a length

Draws a line of 'length' in 'color' starting from coordinate 'x,y' with an 'angle'

`void drawLineAngle(int16_t x, int16_t y, int16_t angle, uint16_t length, uint16_t color, int offset)`

`void drawLineAngle(int16_t x, int16_t y, int16_t angle, uint16_t start, uint16_t length, uint16_t color, int offset)`

`void roundGaugeTicker(uint16_t x, uint16_t y, uint16_t r, int from, int to, float dev,uint16_t color)`

* x: horizontal position (0 -> MAX_WIDTH-1)
* y: vertical position (0 -> MAX_HEIGHT-1)
* angle: the angle in degrees (0 -> 359), counter clockwise, 0 degrees is East
* start: tbd
* length: length of the line in pixels
* color: RGB565 or RGB332 or active color
* offset: tbd

### Draw a horizontal line

Draws a horizontal line of 'length' in 'color' starting at coordinate 'x/y'.

`void drawFastHLine(int16_t x, int16_t y, int16_t w, uint16_t color)`

* x: starting point horizontal position (0 -> MAX_WIDTH-1)
* y: starting point vertical position (0 -> MAX_HEIGHT-1)
* w: width of the horizontal line
* color: RGB565 or RGB332 or active color

### Draw a vertical line

Draws a vertical line of 'height' in 'color' starting at coordinate 'x/y'.

`void drawFastVLine(int16_t x, int16_t y, int16_t h, uint16_t color)`

* x: starting point horizontal position (0 -> MAX_WIDTH-1)
* y: starting point vertical position (0 -> MAX_HEIGHT-1)
* h: height of the horizontal line
* color: RGB565 or RGB332 or active color

### Draw a rectangle

Draws an open or filled rectangle of 'height' and 'width' in 'color' starting at coordinate 'x/y'.

`void drawRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)`

`void fillRect(int16_t x, int16_t y, int16_t w, int16_t h, uint16_t color)`

* x: starting point horizontal position (0 -> MAX_WIDTH-1)
* y: starting point vertical position (0 -> MAX_HEIGHT-1)
* w: width of the rectangle
* h: width of the rectangle
* color: RGB565 or RGB332

Draws an open or filled rectangle in the active color between the coordinates 'x0/y0' and 'x1/y1'.

`void drawRect(int16_t x0, int16_t y0, int16_t x1, int16_t y1)`

`void fillRect(int16_t x0, int16_t y0, int16_t x1, int16_t y1)`

* x0: first coordinate horizontal position (0 -> MAX_WIDTH-1)
* y0: first coordinate vertical position (0 -> MAX_HEIGHT-1)
* x1: second coordinate horizontal position (0 -> MAX_WIDTH-1)
* y1: second coordinate vertical position (0 -> MAX_HEIGHT-1)
* color: active color

### Draw a rounded rectangle
`void drawRoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r, uint16_t color)`

`void fillRoundRect(int16_t x, int16_t y, int16_t w, int16_t h, int16_t r, uint16_t color)`

* x: starting point horizontal position (0 -> MAX_WIDTH-1)
* y: starting point vertical position (0 -> MAX_HEIGHT-1)
* w: width of the rectangle
* h: width of the rectangle
* r: radius of the rounded corner
* color: RGB565 or RGB332

`void drawRoundRect(int16_t x0, int16_t y0, int16_t x1, int16_t y1)`

`void fillRoundRect(int16_t x0, int16_t y0, int16_t x1, int16_t y1)`

* x0: first coordinate horizontal position (0 -> MAX_WIDTH-1)
* y0: first coordinate vertical position (0 -> MAX_HEIGHT-1)
* x1: second coordinate horizontal position (0 -> MAX_WIDTH-1)
* y1: second coordinate vertical position (0 -> MAX_HEIGHT-1)
* color: active color
The radius is fixed to 2.


### Draw a triangle

` void drawTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, int16_t x2, int16_t y2, uint16_t color)`

` void fillTriangle(int16_t x0, int16_t y0, int16_t x1, int16_t y1, int16_t x2, int16_t y2, uint16_t color)`

* x0: x location of the first point of the triangle bottom left
* y0: y location of the first point of the triangle bottom left
* x1: x location of the second point of the triangle middle top
* y1: y location of the second point of the triangle middle top
* x2: x location of the third point of the triangle bottom right
* y2: y location of the third point of the triangle bottom right

### Draw quadrilater by connecting 4 points

`void drawQuad(int16_t x0, int16_t y0,int16_t x1, int16_t y1,int16_t x2, int16_t y2,int16_t x3, int16_t y3, uint16_t color)`

`void fillQuad(int16_t x0, int16_t y0,int16_t x1, int16_t y1,int16_t x2, int16_t y2, int16_t x3, int16_t y3, uint16_t color, bool triangled)'

* x0/x1/x2/x3: x coordinates of the 4 points
* y0/y1/y2/y3: y coordinates of the 4 points
* color: RGB565 or RGB332 color
* triangled: TRUE: higher accuracy but slower drawing

### Draw a polygon

`void drawPolygon(int16_t cx, int16_t cy, uint8_t sides, int16_t diameter, float rot, uint16_t color)`

* cx: horizontal center point of the polygon
* cy: vertical center point of the polygon
* sides: the number of sides (minimum for a polygon is 3)
* diameter: diameter of the polygon
* rot: angle rotation of the polygon (0 ... 359 degrees counter clockwise EAST = 0)
* color: RGB565 or RGB332 color

### Draw a circle

Draws an open or filled circle in 'color' with a given center point 'x/y' and radius 'r'.

`void drawCircle(int16_t x0, int16_t y0, int16_t r, uint16_t color)`

`void drawCircle(int16_t x0, int16_t y0, int16_t r)`

`void fillCircle(int16_t x0, int16_t y0, int16_t r, uint16_t color)`
                             
`void fillCircle(int16_t x0, int16_t y0, int16_t r)`

* x0: center point horizontal position (0 -> MAX_WIDTH-1)
* y0: center point vertical position (0 -> MAX_HEIGHT-1)
* r: radius of the circle in pixels
* color: RGB565 or RGB332 or active color

### Draw an ellipse

`void drawEllipse(int16_t xCenter, int16_t yCenter, int16_t longAxis, int16_t shortAxis, uint16_t color) `

`void fillEllipse(int16_t xCenter, int16_t yCenter, int16_t longAxis, int16_t shortAxis, uint16_t color)`

* x: horizontal coordinate of center
* y: vertical coordinate of center
* longAxis: length of the longest axis in pixels
* shortAxis: length of the shortest axis in pixels
* color: RGB565 or RGB332 color

### Draw a curve

`void drawCurve(int16_t xCenter, int16_t yCenter, int16_t longAxis, int16_t shortAxis, uint8_t curvePart, uint16_t color) `

`void fillCurve(int16_t xCenter, int16_t yCenter, int16_t longAxis, int16_t shortAxis, uint8_t curvePart, uint16_t color)`

* x: horizontal coordinate of center
* y: vertical coordinate of center
* longAxis: length of the longest axis in pixels
* shortAxis: length of the shortest axis in pixels
* curvePart: cuver to draw clockwise 0 = 180-270 / 1 = 270-0 / 2 = 0-90 / 3 = 90-180
* color: RGB565 or RGB332 color



### Draw a pixel mesh

`void drawMesh(int16_t x, int16_t y, int16_t w, int16_t h, uint8_t spacing, uint16_t color)`

* x: horizontal start position
* y: vertical start position
* w: width
* h: height
* spacing: the spacing in between the mesh
* color: the color used for all pixels in the mesh
