## Current plugin and manual

First update the design date if needed.

### JLC files

The JLCPCB plugin button is used to create the release files
within the panel project.

With options checked for auto translations and auto fill.

It creates files for JLC within `panel/production/`.

-   PCB files: zip of Gerber files 
-   PCBA files: bom.csv and positions.cvs

Running the plugin flags the open PCB as modified, but after saving
git shows no changes.

The latest zip in the backups folder holds everything
and has its name trimmed down for the release zip.
After expanding it and creating a test order.

### Images

Panel renders: 
From 3D viewer, File | Export as PNG. 
Appending .front and .back to file save.

Schematic:
We manually screen shot the schematic

We store them all in the wiki/image/ folder.
The main repo readme links there.


## Future CI

Finishing up the GitHub CI is on the list of next things.
