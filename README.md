# FlightGear in the browser (WebAssembly + WebGL2)

Experimental port of FlightGear 2024.x to WebAssembly. Serve this folder over HTTP (GitHub Pages works) and open `index.html`.

Includes real TerraSync scenery around San Francisco (KSFO). First start rebuilds the nav database in the browser (a few minutes).

Controls: W/S pitch, A/D roll, Q/E rudder, R/F throttle, Tab = map, ? = controls. Mouse + FlightGear menu bar also work.

Known issues: nearby ground is untextured/black (large terrain textures are not included), no sound, no online features, slow without a GPU.

`fgdata.data` is split into `fgdata.data.part000..` (GitHub's 100 MB file limit); `index.html` joins them while loading.
