## Dependencies

* [NGHam](https://github.com/skagmo/ngham) (This library was modified for this firmware)
* [DriverLib](http://www.ti.com/tool/mspdriverlib)

## Software Layers

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/software_structure.png">
</p>

## Flowcharts

### Main Flowchart

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/beacon_main_flowchart.png">
</p>

### Initialization Flowchart

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/beacon_init_flowchart.png">
</p>

### OBDH Communication ISR

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/obdh_isr.png">
</p>

### EPS Communication ISR

<p align="center"> 
<img src="https://github.com/floripasat/ttc/blob/master/beacon/doc/eps_isr.png">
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
| Redundancy checksum | 1 |

If a fault on the OBDH module occurs, only the EPS data are transmitted:

| Information | Length (Bytes) |
|:------------------------------------------|:--|
| Satellite ID: "FLORIPASAT" | 10 |
| Batteries voltages | 4 |
| Batteries tempearatures | 6 |
| Total charge of batteries | 2 |
| Solar panels currents | 12 |
| Solar panels voltages | 6 |
| Redundancy checksum | 1 |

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
| TIMER_A0 | Continuous-Overflow | 64 s | EPS communication timeout |
| TIMER_A1 | Continuous-Compare | 1 s | Time control |
| TIMER_B0 | Continuous-Overflow | 64 s | OBDH communication timeout |
