General information:

* All the firmware is written in C
* All the software was developed in the [Code Composer Studio IDE](http://www.ti.com/tool/ccstudio) (Version 7.2.0).
* The Si4463 basic configuration was made in the [WDS](https://www.silabs.com/products/development-tools/software/wireless-development-suite) (Version 3.2.11)

## Dependencies

The beacon software is dependent of the following libraries:

* [NGHam](https://github.com/skagmo/ngham): Used to generate and interpret the NGHam protocol packets (This library was modified for this firmware).
* [DriverLib](http://www.ti.com/tool/mspdriverlib): Used to handle the internal peripherals of the MSP430F6659 uC.

## Software Layers

The image below describes the software layers of the beacon system.

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/software_structure.png" width="500">
</p>

It is composed by five layers:

* Hardware layer: All the TTC hardware (MSP430F6659 and the RF4463F30).
* Drivers layer: The software to make the interface with the hardware (Internal peripherals of the uC, the radio module and the antenna module).
* System layer: General usage functions and resources of the beacon system (like data structures, power management, etc.).
* Application layer: The main beacon software, where all the tasks were implemented.

## Flowcharts

### Main Flowchart

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/beacon_main_flowchart.png" width="225">
</p>

### Initialization Flowchart

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/beacon_init_flowchart.png" width="550">
</p>

### OBDH Communication ISR

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/obdh_isr.png" width="400">
</p>

### EPS Communication ISR

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/eps_isr.png" width="400">
</p>

## Operation Modes

* DEBUG MODE
* TEST MODE
* FLIGHT MODE

## Packets Payload

In the normal satellite operation, the beacon packets contains the following data:

| Information | Length (Bytes) |
|:------------------------------------------|:--|
| Satellite ID: "FLORIPASAT" | 10 |
| Batteries voltages | 4 |
| Batteries tempearatures | 6 |
| Total charge of batteries | 2 |
| Solar panels currents | 12 |
| Solar panels voltages | 6 |
| Overall status of the satellite | 2 |
| Accelerometer and gyroscope | 12 |
| Time since boot | 4 |
| Number of OBDH module resets since launch | 2 |

If a fault on the OBDH module occurs, only the EPS data are transmitted:

| Information | Length (Bytes) |
|:------------------------------------------|:--|
| Satellite ID: "FLORIPASAT" | 10 |
| Batteries voltages | 4 |
| Batteries tempearatures | 6 |
| Total charge of batteries | 2 |
| Solar panels currents | 12 |
| Solar panels voltages | 6 |
| Energy level | 1 |

If a fault occurs in the OBDH and the EPS modules, only the satellite ID is transmitted:

| Information | Length (Bytes) |
|:------------------------------------------|:--|
| Satellite ID: "FLORIPASAT" | 10 |

## USCI Configuration

| MSP Interface | Mode | Connected Components |
|:------|:----------|:--------------------------------------------|
| USCI_A0 | UART RX | EPS Bus |
| USCI_A0 | UART TX | Packets transmission (Only for tests) |
| USCI_A1 | UART TX/RX| Debug |
| USCI_A2 | SPI Slave | OBDH Bus |
| USCI_B0 | SPI Master | Beacon Transceiver|
| USCI_B2 | I2C Master | Antenna Bus |

## Timers

| Timer Interface | Mode | Period | Function |
|:------|:--------------|:-----|:--------------------------------------------|
| TIMER_A1 | Continuous-Compare | 1 s | Time control |
