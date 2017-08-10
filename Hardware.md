
## TTC Hardware

The TTC board is composed by the following components:

* MSP430F6659, as the beacon microcontroller.
* RF4463F30, as the radio module for the beacon and the telemetry link.

## MSP430F6659


## RF4463F30

The NiceRF RF4463F30 is transceiver module based on the Silicon Labs Si4463 radio. This module also contains a PA module to increase the output power up to 31 dBm.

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

More details can be found [here](http://www.nicerf.com/product_153_140.html) and [here](https://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&source=web&cd=1&cad=rja&uact=8&ved=0ahUKEwjojPDy0MvVAhXBSyYKHeEKDLUQFggnMAA&url=https%3A%2F%2Fwww.silabs.com%2Fdocuments%2Fpublic%2Fdata-sheets%2FSi4464-63-61-60.pdf&usg=AFQjCNFuHKAiS9N7Ag77thFQN5wq6RU64g).