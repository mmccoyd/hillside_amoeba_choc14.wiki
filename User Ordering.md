I've ordered from [JLCPCB](https://jlcpcb.com/),
    which seems good for small personal runs.

## Part alternatives

The diodes in the release files are very common and should be in stock,
 but they could be out of stock.
If so, various other diodes would work fine.
Using the existing size of SOD-323 will be the easiest.
But, you may need, or want, to switch to
  a SOD-123 footprint and recreate the panel.

Suitable JLC stock numbers include:

- SOD-323: C2128
- SOD-123: C81598

## Order process

For JLC, these are the steps of their order page process and the
settings I've used.

### Board order settings

-   Board
    -   (Material: FR-4)
    -   (Layers: 2)
    -   (Type: Industrial/Consumer)
-   Specs
    -   (Designs: 1)
    -   Delivery Format: Panel by Customer
    -   Panel Format: columns: 6 x rows: 4
    -   Thickness: 1.2 (As Mill-Max lip pushes board closer to Dactyl base.)
    -   (Color, Finish: Your choice. ENIG isn't needed for keyboards.)
-   High-spec Options
    -   Confirm production file: I usually do yes when PCBA is involved.
    -   Mark on PCB: Order number(Specify a location)

- Board cost: ~$12 for 5 panels, so two small Dactyl keyboards.

### PCBA settings

-   (Economic)
-   (Top Side)
-   Tooling: Added by customer
-   Confirm placement: Yes

- PCBA cost: ~$12


### Bill of Materials

File preview: 
At times this faster quick and dirty preview has flipped the wording
on the panel back.
But the better viewer on the main order page has been correct,
for the same upload.
The order process has a later confirm stage for a final check
if this fast preview is messed up.

-   File provided as: Complete file (else it with give you way too many parts)
-   Load the `bom.csv` and `position.csv` files.

### Component placement

Confirm that the diode images have their negative end, with a '-' sign or a bar,
  by the silkscreen end with the solid bar, not the silkscreen end with no bar.

### Quote and Order

- Cost should be about $24 before shipping.
- Description: Office Appliance | keyboards
- Save to cart
- Shows in cart as item with two subparts (PCB and PCBA)
