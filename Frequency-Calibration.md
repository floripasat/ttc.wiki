A frequency calibration is required at every new board. To perform a frequency calibration, the following items are required:

* A VHF/UHF band spectrum analyzer
* A coaxial cable to connect the TTC output to the spectrum analyzer (with a MCX male connector/adapter at one end of the cable)
* A computer with Code Composer Studio installed

## Instructions

1. Connect the TTC output to the spectrum analyzer using a coaxial cable
2. Power-on the TTC board using [these](https://github.com/floripasat/ttc/wiki/Power-on-the-TTC-module) instructions.
3. Wait for a packet transmission and measure the center frequency of the captured signal in the spectrum analyzer.
4. If the measured frequency meets the specified frequency, the calibration procedure its done. Otherwise, change the defined value in the line 58 of the file <*drivers/radio/rf4463/rf4463_config.h*> ([here](https://github.com/floripasat/ttc/blob/master/firmware/fsat_beacon_msp430/drivers/radio/rf4463/rf4463_config.h#L58)), until the center frequency of the signal reaches the desired value.

> NOTE 1: The calibration parameter of the downlink/uplink radio can be found [here](https://github.com/floripasat/obdh/blob/master/firmware/rf4463/rf4463_config.h#L59).

> NOTE 2: The calibration parameter range is 0 to 255.
