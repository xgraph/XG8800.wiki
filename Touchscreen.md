### Enable/Disable the touchscreen

`void touchEanble(boolean enabled)`

* enabled: TRUE to enable the touscreen / FALSE to disable

### Checks if the touchscreen has been touched

`bool touched(bool safe)`

* safe: always use FALSE
* returns TRUE if the touchscreen has been touched

### Read the touched coordinates

`void touchReadPixel(uint16_t *x, uint16_t *y)`

* x = touched horizontal coordinate in pixels (0 ... MAX_WIDTH-1)
* y = touched vertical coordinate in pixels (0 ... MAX_HEIGHT-1)
