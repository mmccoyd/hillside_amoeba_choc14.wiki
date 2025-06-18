You likely want a 1.2 mm PCB.
Ordering from [JLCPCB](https://jlcpcb.com/) has worked well for me.


## PCB thickness

Using a 1.2 mm thick PCB is best as
    space in a Dactyl can be tight
    and the switches don't need anything thicker.
A 1.2 mm PCB is a common thickness with typically no extra cost.

The Hillside Dactyl 50 is designed for 1.2 mm amoeba.
If you mistakenly order 1.6 mm amoeba, it will be ok, just a few spots will
    have less excess room while fitting the amoeba into the body.


## JLC order process

These are the settings I've used.


### Board order settings

-   Board
    -   (Material: FR-4)
    -   (Layers: 2)
    -   (Type: Industrial/Consumer)
-   PCB Specs
    -   (Designs: 1)
    -   Delivery Format: Panel by Customer
    -   Panel Format: column: 6 x row: 4
    -   *Thickness: 1.2 mm*  (select before doing other stuff as easy to forget)
    -   (Color, Finish: Your choice. ENIG isn't needed for keyboards.)
-   High-spec Options
    -   Confirm production file: I usually do yes when PCBA is involved.
    -   Mark on PCB: Order number(Specify a location)

-   Board cost: ~$12 for 5 panels, so two small Dactyl keyboards.


### PCBA settings

-   (Economic)
-   (Top Side)
-   (Qty: 5)
-   Tooling holes: Added by customer
-   Confirm placement: Yes
-   (Part Selection: By Customer)
-   (Advanced options default)
-   PCBA cost: ~$12


### Bill of Materials

File preview:
At times this faster quick-and-dirty preview has flipped the wording
on the panel back.
But the better viewer on the main order page has been correct,
for the same upload.
The order process has a later confirm stage for a final check
if this fast preview is messed up.

-   File provided as:
    -   Complete file (otherwise it with give you far too many parts)
-   Load the files
    -   `bom.csv`
    -   `position.csv`


### Component placement

Confirm that the diode images have their negative end, with a '-' sign or a bar,
  by the silkscreen end with the solid bar, not the silkscreen end with no bar.


### Quote and Order

- Cost should be about $24 before shipping.
- Description: Office Appliance | keyboards
- Save to cart
- Shows in cart as item with two subparts (PCB and PCBA)


## Alternative diodes

It is possible that the diodes listed could be out of stock,
    though the release file diodes are very common.
Various other diodes would work fine.
Using the existing size of SOD-323 will be the easiest.
But, you may need, or want, to switch to
  a SOD-123 footprint and recreate the panel.

Suitable JLC stock numbers include:

- SOD-323: C2128    small
- SOD-123: C81598   larger


