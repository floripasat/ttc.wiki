## Required Softwares

* [GQRX](http://gqrx.dk/) (For just receive the signal)
* RTL-SDR drivers (The GRQX will install all the required drivers)
* [FloripaSat GRS](https://github.com/floripasat/grs) (For receive the signal and data)

> NOTE: For Windows platform, you can use the [SDR#](https://airspy.com/download/) software. It's usage is similar to the GRQX.

### Supported SDRs

* [RTL-SDR](https://www.rtl-sdr.com/)
* [FunCube Dongle Pro+](http://www.funcubedongle.com/)

## Receiving the beacon signal

1. Open the GQRX software.

## Receiving the beacon data

1. Open the FloripaSat GRS software
2. Connect a the SDR device
3. Select the source of the signal
4. Press the play button in the beacon frame.
5. A new window will appear in the screen, with the FFT and Waterfall plot of the received signal (in real time) of the connected SDR.
6. Power on the beacon module of the TTC board.
7. Adjust the frequency of the receive to the center frequency of the beacon signal (Use the FFT and the Waterfall plot for that).
8. With the correct frequency sinthonization, the beacon data should appear in the main window of the FloripaSat GRS softwate.

> NOTE: You can find more infortation about the FloripaSat GRS software in its [github repository](https://github.com/floripasat/grs).
