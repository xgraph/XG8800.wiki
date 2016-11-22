### Define a windows for scrolling

`void XGLCD::setScrollWindow(int16_t XL,int16_t XR ,int16_t YT ,int16_t YB)`

* XL: leftmost position of scroll window
* XR: rightmost position of scroll window
* YT: top position of scroll window
* YB: bottom position of scroll window

### Do the actual scrolling

`void scroll(int16_t x, int16_t y)`

Scrolls the scroll window x pixels in the horizontal direction and y pixels in the vertical direction

### Set the scrolling mode

`void XGLCD::setScrollMode(enum RA8875scrollMode mode)`

* LAYER1ONLY: this is de default als scrolls in layer 1
* LAYER2ONLY: scrolling in layer 2
* SIMULTANEOUS: scrolling in both buffer simultaneously
* BUFFERED: buffers scrolling while using layer 2 as a buffer

The 5.0" and 9.0" XG8800 both use the complete video memory as a frame buffer, layer 1. Layer 2 is not available unless the color depth is reduced to 256 colors.

