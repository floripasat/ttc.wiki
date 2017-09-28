> NOTE: This tutorial covers how to power-on the TTC board in test benches during development stage. During the satellite operation, the power source of the TTC board is an [EPS](https://github.com/floripasat/eps) module connected directly to the PC104 connector.

To power-on the TTC module, there are three different possibilities:

* Using three different power sources: one for the MCU, one for the beacon radio module and one for the telemetry radio module.
* Using two different power sources: one for each radio module (in this case, the beacon MCU is powered using the JTAG bus).
* Using just one power source to all components (THIS METHOD IS NOT SAFE: there is no control over the power consumption of each component).

To test just the beacon, there is no need to power-on the telemetry radio module. Turning on the telemetry radio only makes sense if an external module is connected and controlling it (Like an OBC or an OBDH).

The connections reference of the TTC board can be found in [External Connections](https://github.com/floripasat/ttc/wiki/External-Connections).

> TIP: A power source with current control (or limitation) is recommend during the development stage.

> CAUTION: To prevent RF signal reflection, and a possible damage to the radio modules. ALWAYS connect an antenna before power-on the radio modules of the TTC board.

## Using an external power source for the beacon MCU

### Power-on the beacon MCU

* Set an output of a channel of the power source to 3,3 V and 30 mA (Cut-off current).
* Connect the positive cable to the H2A-14 or H2B-14 pin of the PC104 connector.
* Connect the ground cable to any GND pin of the PC104 connector.
* Turn on this channel of the power source.

### Power-on the beacon radio module

* Set another output of a channel of the power source to 5,0 V and 500 mA (Cut-off current).
* Connect the positive cable to the H1A-26 pin of the PC104 connector.
* Connect the ground cable to any GND pin of the PC104 connector.
* Turn on this channel of the power source.

### Power-on the telemetry radio module

* Set another output of a channel of the power source to 5,0 V and 500 mA (Cut-off current).
* Connect the positive cable to the H1A-25 pin of the PC104 connector.
* Connect the ground cable to any GND pin of the PC104 connector.
* Turn on this channel of the power source.

## Using the JTAG as power source for the beacon MCU

In this case, to power on the beacon MCU, just connect a jumper in the P4 connector of the board and after, connect a [MSP-FET](http://www.ti.com/tool/msp-fet) debbuger to the JTAG connector.

The procedure to power-on the radio modules is the same as above.
