This tutorial has the purpose of generate a source code file with basic configuration parameters of the radio module. For it, the WDS software from Silicon Labs will be used (version 3.2.11.0).

You can download the WDS software [here](https://www.silabs.com/products/development-tools/software/wireless-development-suite). Unfortunately, the software in only available for Windows platforms.

## Steps

After the installation of the software, the procedures to configure the beacon radio are described bellow (When a parameter to configure the telemetry link radio differs from the beacon radio, a note describes the difference).

### Step 1

- Open the WDS software.
- The following box will appear in the center of the window.
- Click in "Simulate radio" and go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-1.png">
</p>

### Step 2

- In the list of radios that appeared on the new window, select the chip type "Si4463" .
- In the revision column, select "B1".
- Click on "Select Radio" to go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-2.png">
</p>

### Step 3

- Select "Radio Configuration Application".
- Click on "Select Application" to go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-3.png">
</p>

### Step 4

- In the "Frequency and power" tab, change the base frequency to 145,9 MHz.
- Change the channel spacing to 0 kHz.
- Change the crystal tolerance to 10,0 ppm (Both RX and TX).
- Go to the next step.

> NOTE: For the telemetry link module, the base frequency is 437,9 Mhz.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-4.png">
</p>

### Step 5

- In the "RF parameters" tab, change the modulation type to "2GFSK".
- Change the the data rate to 1,2 kbps
- Change the deviation to 2,5 kHz
- Go to the next step.

> NOTE: For the telemetry link module, the data rate is 2,4 kbps and the deviation is 2,5 kHz.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-5.png">
</p>

### Step 6

- In the "Packet" tab, many subtabs will appear. In "Preamble" change the "Preamble TX length" to 4 bytes.
- Again, in "Preamble", change the "Preamble pattern" to "Std. 1010 pattern (>= 32 and < 40 bits)".
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-6.png">
</p>

### Step 7

- In the "Sync Word" tab, change the sync word length field to "4 bytes".
- In the "Sync Word (on air int.)", enter the following sequence: 5D E6 2A 7E. This sequence is the sync word used by the NGHam protocol.
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-7.png">
</p>

### Step 8

- In the "Field 1" tab, change the "Field length" to 50 bytes.
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-8.png">
</p>

### Step 9

- In the "Variable length config" tab, there is no values to change.
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-9.png">
</p>

### Step 10

- In the "CRC config" tab, choose "No CRC." in "CRC polynomial".
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-10.png">
</p>

### Step 11

- In the "Whitening config" tab, there is no values to change.
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-11.png">
</p>

### Step 12

- In the "Field config" tab, there is no values to change.
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-12.png">
</p>

### Step 13

- In the "Interrupts" tab, there is no values to change.
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-13.png">
</p>

### Step 14

- In the "GPIO and FRR" tab, enable pullup in GPIO1 and choose "TX_FIFO_EMPTY - This output is..." as functionality.
- Enable pullup in GPIO2 and choose "RX_STATE - This output is..." as functionality.
- Enable pullup in GPIO3 and choose "TX_STATE - This output is..." as functionality.
- Enable pullup in NIRQ and choose "Active low interrupt signal" as functionality.
- Enable pullup in SDO and choose "SDO - Output SPI Serial data out." as functionality.
- Select "Global status" for the "Fast Response Register A".
- Select "Global interrupt status" for the "Fast Response Register B".
- Select "Packet Handler status" for the "Fast Response Register C".
- Select "Chip status status" for the "Fast Response Register D".
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/latex/figures/wds-tutorial-14.png">
</p>

### Step 15

- Click in "Generate Source" and select the ".h" type of source.
- The software will ask where to save the generated file.
- The generated *.h file must be copied to the directory of the rf4463 driver.

## Final remarks

This tutorial has the objective of generate a basic configuration parameters of the radio, some functionalities of the radio are not covered by the WDS software, and so, must be configured/controlled in the device driver.
