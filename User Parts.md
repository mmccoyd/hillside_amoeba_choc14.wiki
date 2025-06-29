# Parts

Each amoeba needs a diode, a switch, and possibly Mill-Max sockets.
Plus wire between the amoebas and to the MCU.
The diode can be done with PCBA by many PCB fabricators.


|   | Part           | Type                     | Num | Cost | Shop     |
|---| ---            | ---                      | ---:| ---: | ---      |
|   | Diode          | SOD-123                  | 1 per amoeba |   |          |
|   | Socket         | Mill-Max  7305-0-15-15-47-27-10-0  | 2 per amoeba | \$33 / 100 | [Mouser][Mouser-millmax], [DigiKey][DigiKey-millmax] |
|   | Switch         | Choc v1                  | 1 per amoeba  |        |            |   |
|   | Wire single    | 30 AWG silicone stranded, between amoeba   |  |  \$5 | [Adafruit][Adafruit-wiresilicone]  |
|   | Wire ribbon    | 30 AWG silicone stranded, to shield        |  |  \$5 | [Adafruit][Adafruit-ribbonsilicone] |

[Mouser-millmax]: https://www.mouser.com/ProductDetail/Mill-Max/7305-0-15-15-47-27-10-0?qs=QVz7UnnaAAGZJgZDI7Hd%2FA%3D%3D
[DigiKey-millmax]: https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/7305-0-15-15-47-27-10-0/1765737
[Adafruit-wiresilicone]: https://www.adafruit.com/product/2003
[Adafruit-ribbonsilicone]: https://www.adafruit.com/product/3889


## Diode

The amoeba use a small-signal diode in the SOD-123 form factor,
    for which 1N4148 is most commonly used.

If you're hand soldering the diodes,
a widely available manufacturer is the Vishay with their 1N4148W available from
[AdaFruit](https://www.adafruit.com/product/5099) \$5/100,
[Mouser](https://www.mouser.com/ProductDetail/Vishay-Semiconductors/1N4148W-E3-08?qs=bTzheeSci6TVjpxfjjRVMw%3D%3D),
[DigiKey](https://www.digikey.com/en/products/detail/vishay-general-semiconductor-diodes-division/1N4148W-E3-08/3104405).
SOD-123F diodes, with flat legs, have the same general footprint
    and can be easier to handle, but aren't as common.

If you're doing PCBA and the diodes in the PCBA files are out of stock,
    [JLC Parts](https://jlcpcb.com/parts/2nd/Diodes/Switching_Diodes_2952)
    has many SOD-123 1N4148W signal diodes
Using the basic or preferred level parts will be more economical.

-   Basic: C81598
-   Preferred: C7420318
-   Extended: C2099, plus many others.

Alpha.3 and prior used the smaller SOD-323 diodes
    of which JLC has C2128 for PCBA.

## Mill-Max

I listed the
  [7305-0-15-15-47-27-10-0](https://www.mouser.com/ProductDetail/Mill-Max/7305-0-15-15-47-27-10-0?qs=QVz7UnnaAAGZJgZDI7Hd%2FA%3D%3D),
    at \$33 per 100,
    as they have low overall height, a modest lip height
    and solder fine with a little attention.

A thicker lip means the PCB gets pushed down more below
 the switch bottom.
For this reason in general I recommend getting the
 amoebas as a 1.2 mm PCB.
 Or possibly a 1.0 mm one if you go for the
 0305-2-15-80-47-80-10-0,
 which has a .64 mm lip and the longest length.

If you know you will not take the switches off the board,
you can just solder the switches directly to the amoeba.

Mill-Max options:

- The cheap 0305-2-15-80-47-80-10-0 are easy to solder
  but their thick lip means the PCB will sit lower.
  Unfortunately, they also make the amoeba sit tilted
    on the switch when you push them down.
  Electrically they're fine, but they add a level of
   "not everything feels right" to the installation
   and they don't seat the switch posts as deeply.
   Lip height .64 mm.
- The 7305 seem the best choice.
  They do take more attention while soldering due to the low height below the PCB.
  But they allow the switch to seat more fully into the amoeba,
  extend no further down than the switch pins, are moderately priced,
  and their lip height doesn't cause noticeable tilt to the amoeba.
  Their small lip height is already accounted for by the switch and amoeba socket
  in the keywell.
  Their minimal height below the PCB is also great for the home row
  of an ultra low profile effort.
  Lip height .36 mm.
- The 3305-1-15-15-47-27-10-0 longer body below the PCB make them very easy to solder.  But they need more room below the switch.
  Their minimal lip height means they don't cant the amoeba at all.
  But they're expensive.
  Lip height .25 mm, length 3.94 mm.
   [DigiKey](https://www.digikey.com/en/products/detail/mill-max-manufacturing-corp/3305-1-15-15-47-27-10-0/13901953)


## Wire

Solid or stranded wire up to 22 AWG fits fine.
I just like silicone covered wire as it never melts no mater what I do near it,
    but it usually only comes as thin and stranded.
It just depends on what wire you want for the matrix.
