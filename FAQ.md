1. What is TT&C? What is it for?  

Telemetry, Tracking and Command is the communication module of FloripaSat,whose function is to make the communication between Ground Station and satellite. To transmist is necessary two sub-modules: the first one is beacon that transmit in VHF, and another one is to transmit in UHF the temeletry and reciever commands. The radios are command by Radio Frequency.

2. Qual a função do beacon? What data is present?
The beacon is a sub-module and is responsible to transmit periodically (every 10 seconds) some basic telemetry and the identification data (ID). The beacon ervy time will transmit, except case the satellite be in hibernation or shutdown mode. The data are listed on this [link](https://github.com/floripasat/ttc/wiki/Beacon-Software#packets-payload) and was added because are fundamental information.

3. Which frequencies are used by the TTC?   
The frequencies are: 
* 145,9 Mhz to beacon;
* 437,9 Mhz to the transceiver.

4. What is the minimum power needed to transmit to TTC?  
The CubeSat will have the RF power output to the transmitting antenna input no greater than 1,5 W. But, will have the RF power output to the transmitting antenna input no less than 1,0 W (or 30 dBm).

4. What is the transmission rate?  
The TTC transmit data at a baud rate of 1200 bps.

5. What modulation/protocol is used?  
This module shall modulate and demodulate information using GFSK. The TT&C beacon shall transmit packet in both NGHam and AX.25 protocols. A same beacon packet must be transmitted in both NGHam and AX.25 protocols.

6. There is some kind of data verification when some transmission is received?    
Yes,

7. What is the maximum range needed to receive the TTC signals?  
The maximum range is __km.