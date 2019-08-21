The non-volatile memory of the TTC module must be reset after the first firmware upload or during the development process. To execute this procedure, follow the steps below:

1. Open the file [config.h](https://github.com/floripasat/ttc/blob/master/firmware/fsat_beacon_msp430/config/config.h) with a text editor
2. Change the value of the [line 65](https://github.com/floripasat/ttc/blob/master/firmware/fsat_beacon_msp430/config/config.h#L65) from ```0``` to ```1```.
3. Compile and flash the code to the board
4. [Power-on the module](https://github.com/floripasat/ttc/wiki/Power-on-the-TTC-module) for at least 5 seconds
5. Change the value of the [line 65](https://github.com/floripasat/ttc/blob/master/firmware/fsat_beacon_msp430/config/config.h#L65) again to ```0```
6. Compile and flash the code to the board