# FlightGear in the browser (WebAssembly + WebGL2)

Experimental port of FlightGear 2024.x to WebAssembly. Serve this folder over HTTP (GitHub Pages works) and open `index.html`.

Status: renders the sky and atmosphere with the real FlightGear GUI. There is no scenery, so the ground is black. First start rebuilds the nav database in the browser (a few minutes). Sound, TerraSync and online features are off.

`fgdata.data` is split into `fgdata.data.part000..004` (GitHub's 100 MB file limit); `index.html` joins them while loading.
