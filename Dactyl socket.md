For those who might want to use the amoeba in a Dactyl design,
    this is the layout of the Amoeba sockets that I used for the
    Hillside Dactyl 50.
Eventually I may get a build123D model this up.

Everything extends down from the switch plate plane.
The main areas are centered around the center point of the switch.
All dimensions are in mm.

-   Main body
    -   Outside: 17.5 x 16.7
        -   Giving a gap of .5 between columns and a .3 joint zone 
            between switches within a column.
    -   Inside: 13.8 x 13.8 (standard choc dimension)
    -   Down 2.2 (standard choc dimension)
-   Clip notch
    -   Inset into wall .35
    -   Top: 1.0 down from switch plate plane
    -   Height within notch: 1.2 near switch
    -   Length: 11.0
    -   Camfer
        -   .3 in height, .35 into the wall
        -   To ensure switches can come back out. 
            Could make closer to just a horizontal ceiling in the notch
-   Amoeba side rails
    -   Outside: same as main body.
    -   Inside: 
        -   x width: 14.3 (A tad wider than the amoeba for tolerances)
        -   y: extent all the way to the main body outside edge
    -   Depth: 1.6  (normal depth of a standard PCB)
    -   Giving walls of 1.6 x 1.6 in the PCB area per side of each column.
-   Amoeba alignment tabs
    -   Position: centered 2.85 from north edge of side rails
    -   Size
        -   0.7 in toward the center
        -   1.4 long
        -   Height: same as side rails
    -   Camfer: xy: 0.25, z: 0.3, on the lower exposed edges
    -   Intended to keep the amoebas generally tidy in their intended spot
        as they and all their wires are test fit in the dactyl body.
-   PCB lifter for Mill-Max
    -   Extends the north and south parts of the main body
        further down between the side rails.
    -   Depth: 0.36
    -   To account for expected thickness of the Mill-Max sockets
        on the top side of the amoebas.
        Helps create a level bottoming out of the amoeba onto
        the switch in the socket instead of a half canted result
        caused by the Millmax on only one part of the amoeba
        preventing it from sitting fully flush onto the switch.
        Instead it sets fully flat into the socket body.
    -   Recommend using 1.2 mm PCBs for Amoeba as more isn't needed
        and because the lifter uses up some of the standard thickness.
