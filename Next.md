## Future

-   KiBot build working.
    - Steal CI PCBA build from the Dactyl shield project
-   Smaller solder holes could be reasonable.
    22 AGW is rather thick to allow for.
    Though ease of inserting a stranded wire tip is important.

## Future maybe

-   Screws and/or a lip to hold the amoebas solid to the case.
    Maybe with an alignment notch.
    Maybe a lip on one side to hold that side in and a screw on the other side.
    Toward reinserting switches without needing access to the case insides.
-   Tighter tolerances for the edge cut and a snugger case socket
    so amoeba position is more fixed to allow smoother switch insertion
    from above without access to the case insides.
    Though it requires Standard PCBA and adds $8 to the PCB cost.
    And the 3D printed case has the looser tolerances.

## Future options (but likely not by me)

-   Flexible PCBs, especially if a bare LED is added.
    Although that will prefer one column curvature.
-   Bare LED backlight 
    to illuminate and orient to in the dark.
    Though shine through letters are less common with sculpted keycaps.
    The diode would need a new spot, unless it and the LED can fit in the recess
    with really tiny components.
    The only other available diode spot is by extending the amoeba up or
    down past the switch body.
    Double sided seems a poor choice, as it will tilt the switch/PCB.
    A bare LED adds one wire, which should fit.
    This might mean moving the side alignment notch down to reuse the side
    stem holes as notches, which would break backward case compatibility.

## Not planned

-   Kailh sockets, as they asymmetrically stick outside each columns width
    requiring closer integration with the case.
    And would seem to weaken the column side walls.
    It is likely possible, but by extending the side walls up into the
    below-keycap area for strength.
-   Narrower amoeba, for tighter spacing or stronger columns.
    Using an open notch in the side center for the side stems.
    But there may not be a need, for a Dactyl of modest row count.
    Would break backward compatibility with cases.
-   Remove plating from the front of the row/col holes.
    Some may need the "push long lead through, solder, clip off" approach.
-   Choc tiny stub hole click-bar mount point next to the LED.
    -   There for a click bar mounting hole, which makes little sense here.
    -   Better to just document here and skip.
-   Non uniform panel spacing to match pinkie/index and ring/middle.
    As a means to show that the center wiring should be longer.
    It would mean adding a fair bit more empty space in the middle,
    so more fabrication space used for empty air.
    Plus that space varies anyway based on the Dactyl.
    So it seems not a great idea.
