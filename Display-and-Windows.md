### Clear the complete video memory

Clears independent of the selected LCD resolution or color depth the complete video memory. The video memory might contain several video buffers, all of them are cleared.

`void clearMemory(bool stop)`

* stop: FALSE (TRUE not allowed)

### Clear the active window video memory

`void clearActiveWindow(bool full)`

* full: FALSE: clear current window
* full: TRUE: clear full window