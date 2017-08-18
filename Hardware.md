
## TTC Hardware

The TTC board is composed by the following main components:

* MSP430F6659, as the beacon microcontroller.
* RF4463F30, as the radio module for the beacon and the telemetry link.

In the image below, a general hardware diagram can be seen:

![](https://github.com/floripasat/ttc/blob/master/doc/hardware_diagram_small.png)

## MSP430F6659

The beacon microcontroller is the [MSP430F6659IPZR](http://www.ti.com/product/MSP430F6659).

## RF4463F30

The NiceRF [RF4463F30](http://www.nicerf.com/product_153_140.html) is a transceiver module based on the Silicon Labs [Si4463](https://www.silabs.com/documents/public/data-sheets/Si4464-63-61-60.pdf) radio. This module also contains a PA module to increase the output power up to 31 dBm.

### Si4463 Features

| Characteristic | Value |
|:------------------|:-----|
| Frequency range | 119-1050 MHz |
| Receiver sensitivity | -126 dBm |
| Modulation | (G)FSK, 4(G)FSK, (G)MSK and OOK |
| Max. output power | +20 dBm |
| PA support | +27 to 30 dBm |
| Ultra low current powerdown modes | 30 nA shutdown, 50 nA standby |
| Data rate | 100 bps to 1 Mbps |
| Power supply | 1,8 to 3,6 V |
| TX and RX FIFOs | 64 bytes for each or 129 bytes shared | - |
