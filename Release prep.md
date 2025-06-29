This is my release preparation process.
It may also be of use to those fabricating after making modifications.


## Build artifacts from JLCPCB plugin and manual

First update the design date and version if needed.

### JLC files

In PCBViewer for the panel, use the JLCPCB plugin button with options

-   Apply automatic translations
-   Apply automatic fill.
-   Exclude DNP components

Files are created for JLC within `panel/production/`.

-   Amoeba...zip: the Gerbers
-   bom.csv: for PCBA
-   positions.csv: for PCBA
-   backups/Amoeba...zip: Gerber zip, bom, and positions

Running the plugin flags the open PCB as modified, but after saving
git shows no changes.

and has its name trimmed down for the release zip.
After expanding it and creating a test order.


### Images

-   Schematic: File | Plot 
-   Panel: Using 3D viewer: File | Export as PNG.
    Append .front and .back to file save.
-   Store them all in the wiki/image/ folder,
    as the main repo readme links there.


## Release note and formal release

-   Create a new release note draft with tag
-   Add the above build artifacts
-   Release


## Future CI

Finishing up the GitHub CI is on the list of next things.
