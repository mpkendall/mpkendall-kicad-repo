# My personal formatting rules
Here's a collection of some of the formatting/naming/style rules I use, mostly for personal reference.

## General
* use mils in schematic and mm in pcb where possible
* always label files, folders, and outputs clearly with version/date
* prefer underscores over spaces in filenames
* keep consistent capitalization (loose)

## Schematic

### General (naming, layout)
* always rotate the net label so it's not hanging off the pin/wire (opposite from default)  
* avoid global labels where they're not required
* always name labels with their function, more specific if needed
    * ex: `USB_D+`, `USB_D-`
    * ex: `RP_USB_D+`, `RP_USB_D-`
* group related components logically (decoupling caps near ICs, filters inline [unless space constrained], etc.)
* align power and ground symbols consistently across pages (POWER ALWAYS UP, GROUND ALWAYS DOWN)
* avoid 4-way wire junctions
* label key nodes (like test points, clocks, reference voltages) even if obvious
* keep signal flow generally left-to-right, top-to-bottom
* always add short sections of wire between symbols, including power to make it obvious it's connected
* avoid special symbols where possible. use the `~{NAME}` format for labels if inverse
* put distributor part numbers in a different field if needed (ex: JLCPCB, DigiKey, etc.)

### Value Fields
#### Passives
* never leave a value without a unit
    * R for resistance (i tend to not use the omega symbol)
    * F for capacitance
    * H for inductance
* use standard value notation (`4.7kR`, `10uF`, `100MHz`)
* prefer decimal rather than putting the unit in-between
    * ex: `4.7kR`, not `4k7R`
* only specify other parameters in value field if important or sensitive

#### Actives
* always specify full MANUFACTURER part number (e.g. `BSS138`, `LM1117-3.3`)
* ref designator doesn't really matter as long as it's consistent. i like the default kicad designators
    * ex: don't use `IC1` if `U1` is used somewhere else

### Connectors & Interfaces
* name connectors by function, not just order (`J1 - USB`, `J2 - UART`, etc.)
* label pin functions on schematic, not just on footprint
* include mounting holes and shields if electrically relevant

### Power
* keep separate nets for different voltage rails (`+3.3V`, `+5V`, `VBAT`, etc.)
* keep power ground nets separate even if it connects to the main board ground
* decoupling caps: place near device, value close to datasheet recommendation
* show polarity on polarized components
* include power sequencing or protection notes where applicable
* decoupling caps: generally match PCB layout (larger values farther, lower values closer)
* i like the `Earth` symbol, doesn't really matter as long as it's consistent

## PCB
* keep silkscreen off pads
* generally avoid via-in-pads
* uh not much else here, just follow good electrical practice mostly
