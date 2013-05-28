# Sprint 1: Star Map, Take One

## Objectives

### Graphical client
* Sends an "init world" request to generate galaxy on start up
* Displays a star map
* Map view showing a 2D top-down view of galaxy
* Initially, can count on galaxy fitting in the view, scrolling can be implemented later
* Detail view showing information on selected star

### Server
* Game core should be independent from "transport layer"
* For now, only bother with the HTTP transport
* On start up, initialize transport layer
* Receive commands ("init world" for now) from the transport layer
* Send replies to the transport layer

### Galaxy generator
* Self-contained, with a convenient API for server core to call
* Generates a galaxy of given size (number of star systems)
* Different star types (size, spectral type, luminosity), according to Hertzsprung-Russell diagram
* Different system types: single, binary, trinary, quadruple (, quintuple, sextuple?)
* Systems consist of a main star and (a) possible companion(s), both main and companion(s) possibly a binary pair - ie. a hierarchy of single or binary stars
* Somewhat realistic statistical distribution
* Coordinates should be somewhat flat (X/Y axis), but minor Z variations would be a plus in case 3D is ever wanted
* Should clutter stars to "local groups" to give birth "strategic bottle necks" between groups in the map
