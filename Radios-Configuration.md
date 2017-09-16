This tutorial has the purpose of generate a source code file with basic configuration parameters of the radio module.

The used version of the WDS in this tutorial is the 3.2.11.0.

You can download the WDS software [here](https://www.silabs.com/products/development-tools/software/wireless-development-suite). Unfortunately, the software in only available for Windows platforms.

## Steps

After the installation of the software, the procedures to configure the beacon radio are described bellow (When a parameter to configure the telemetry link radio differs from the beacon radio, a note describes the difference).

### Step 1

- Open the WDS software.
- The following box will appear in the center of the window.
- Click in "Simulate radio" and go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/1.PNG">
</p>

### Step 2

- In the list of radios that appeared on the new window, select the chip type "Si4463" .
- In the revision column, select "B1".
- Click on "Select Radio" to go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/2.PNG">
</p>

### Step 3

- Select "Radio Configuration Application".
- Click on "Select Application" to go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/3.PNG">
</p>

### Step 4

- In the "Frequency and power" tab, change the base frequency to 145,9 MHz.
- Change the channel spacing to 0 kHz.
- Change the crystal tolerance to 10,0 ppm (Both RX and TX).
- Go to the next step.

> NOTE: For the telemetry link module, the base frequency is 437,9 Mhz.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/4.PNG">
</p>

### Step 5

- In the "RF parameters" tab, change the modulation type to "2GFSK".
- Change the the data rate to 1,2 kbps
- Change the deviation to 2,5 kHz
- Go to the next step.

> NOTE: For the telemetry link module, the data rate is 2,4 kbps and the deviation is 2,5 kHz.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/5.PNG">
</p>

### Step 6

- In the "Packet" tab, many subtabs will appear. In "Preamble" change the "Preamble TX length" to 4 bytes.
- Again, in "Preamble", change the "Preamble pattern" to "Std. 1010 pattern (>= 32 and < 40 bits)".
- Go to the next step.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/6.PNG">
</p>

### Step 7

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/7.PNG">
</p>

### Step 8

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/8.PNG">
</p>

### Step 9

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/9.PNG">
</p>

### Step 10

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/10.PNG">
</p>

### Step 11

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/11.PNG">
</p>

### Step 12

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/12.PNG">
</p>

### Step 13

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/13.PNG">
</p>

### Step 14

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/doc/wds_tutorial/14.PNG">
</p>

### Step 15

- Click in "Generate Source" and select the ".h" type of source.
- The software will ask where to save the generated file.
- The generated *.h file must be copied to the directory of the rf4463 driver.

## Final remarks

This tutorial has the objective of generate a basic configuration parameters of the radio, some functionalities of the radio are not covered by the WDS software, and so, must be configured/controlled in the device driver.

