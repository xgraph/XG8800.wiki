The memory of the RA8875 (5.0" and 9.0" XG8800) can be used for two video buffer, layer 1 and 2. For a 800x600 resolution (XG8800) the complete memory is needed for one video buffer with a color depth of 64k colors. When needed the two layer system can be enabled but only with a color depth of 256 colors.

### Enable/Disable layers

`void useLayers(boolean on)`

* on: ENABLE/DISABLE layers. When enabled the color depth is automatically reduced to 256 colors.

Other function descriptions will be added later.