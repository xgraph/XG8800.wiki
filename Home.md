# XGLCD Arduino Library Function Reference

## Graphic Primitives

### clearMemory()

Clears independent of the selected LCD resolution or color depth the complete video memory. The video memory might contain several video buffers, all of them are cleared.

`// SYNTAX`
`tft.clearMemory(bool stop);`

Argument:
stop : TRUE or FALSE

Return value: none