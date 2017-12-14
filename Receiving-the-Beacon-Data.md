## Required Softwares

* [GQRX](http://gqrx.dk/) (For just receive the signal)
* RTL-SDR drivers (The GRQX will install all the required drivers)
* [FloripaSat GRS](https://github.com/floripasat/grs) (For receive the signal and data)

> NOTE: For Windows platform, you can use the [SDR#](https://airspy.com/download/) software (It's usage is similar to the GRQX). In this case, you will only be able to receive the signal, for now, the FloripaSat GRS software is not available for Windows.

### Supported SDRs

* [RTL-SDR](https://www.rtl-sdr.com/)
* [FunCube Dongle Pro+](http://www.funcubedongle.com/)

## Receiving the beacon signal

In this method, you will not be able to see the beacon data in real time. This only shows the presence of the beacon signals in the air.

The instructions to receive the beacon signal in the GQRX are available bellow:

1. Open the GQRX software.
2. Configure it for your SDR model.
3. Press the power button on the upper left corner.
4. Select the frequency to 145,9 MHz.
5. Wait the spectrum of the beacon signal appear.

The figure bellow, illustrates the reception of the beacon signal in the GQRX software.

![](https://github.com/floripasat/ttc/blob/master/doc/receiving_signal_tutorial/beacon-signal-gqrx.png)

## Receiving the beacon data

Using this method, you will be able to see the beacon (and the telemetry) data in real time on the computer screen. For that, the [FloripaSat GRS](https://github.com/floripasat/grs) sofware is required.

1. Open the FloripaSat GRS software
2. Connect a the SDR device
3. Select the source of the signal
4. Press the play button in the beacon frame.
5. A new window will appear in the screen, with the FFT and Waterfall plot of the received signal (in real time) of the connected SDR.
6. Power on the beacon module of the TTC board.
7. Adjust the frequency of the receive to the center frequency of the beacon signal (Use the FFT and the Waterfall plot for that).
8. With the correct frequency sinthonization, the beacon data should appear in the main window of the FloripaSat GRS softwate.

Spectrum of the beacon signal:

![](https://github.com/floripasat/ttc/blob/master/doc/receiving_signal_tutorial/beacon-signal.png)

Decoded beacon data:

![](https://github.com/floripasat/ttc/blob/master/doc/receiving_signal_tutorial/beacon-data-grs.png)

> NOTE: You can find more infortation about the FloripaSat GRS software in its [github repository](https://github.com/floripasat/grs).
