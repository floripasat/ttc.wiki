This tutorial is a reference to compile, build and flash the firmware of the beacon of the TTC module.  All the software development was made using the [Code Composer Studio (CCS) IDE](http://www.ti.com/tool/CCSTUDIO), version 7.3.0. To load the code into the TTC MCU, the [MSP-FET](http://www.ti.com/tool/MSP-FET) can be used.

## Creating the project

After the download and installation of the CCS, open it and create a new project with following steps:

1. Go to "File" -> "New" -> "CCS Project"
2. The following window will appear on the screen:

<p align="center">
<img src="https://github.com/floripasat/ttc/blob/master/doc/compiling_tutorial/ccs_project.png">
</p>

3. On "Target", select MSP430F6659
4. On "Project name", enter the name of the project (It can be "beacon", "beacon_firmware", or whatever name you want)
5. On "Project templates and examples" box, select "Empty project".
6. Click on "Finish"

Now the beacon project with the correct parameters has been created, and the project source code files must be moved to the project directory. Copy the files inside the "beacon" folder from the [TTC git repository](https://github.com/floripasat/ttc) to the project folder.

> TIP: During the installation of the CCS, only the MSP430 family is necessary for this project, the other families are not necessary and can be disabled.

## Compiling and building

To compile and build the firmware, click on "Project" -> "Build Project". If the process finish with no errors, the code is ready to go to the MCU of the beacon.

## Flashing

To load the code into the board, connect the [MSP-FET](http://www.ti.com/tool/MSP-FET) in the computer and follow the [power-on tutorial](https://github.com/floripasat/ttc/wiki/Power-on-the-TTC-module).

With the board turned on and the MSP-FET connected, click on "Run" -> "Debug" or just press F11. If no errors occur, the firmware was loaded succesfully to the board.
