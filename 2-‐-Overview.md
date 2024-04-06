# Hardware

## Linkit Core

### Block Diagram

The CLS GenTracker is to be largely based on the existing V3 Arribada tracker design, in terms of component selection, with the exception that it
is designed on a single PCB with a smaller overall footprint. 
Additionally, it is equipped with a wireless charging circuit using the STWLC68 part (and a solar panel manager with the SPV1050).

A reduced package size GPS receiver chip is used in the ZOE-M8Q. This device variant has no internal flash memory and must therefore be
programmed with its configuration each time it is powered on.

The IS25LP128F part is retained which provides 128Mbit of flash memory and the ARTIC_R2 transceiver is identical to that used on the previous
satellite board.

The main system processor is the ISP1807-LR which uses the nRF52840 core and BLE technology which built-in antenna.

Whilst a USB port is to be provisioned for on the hardware, the primary use-case for device programming will be via BLE.

<p align="center">
  <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/1c5c3705-ac69-42c6-93a8-c4ae5d6e2fbe" alt="Image Description" width="50%">
</p>

The image below showcases the top face of the Linkit CORE v3 board, highlighting its various constituent elements.

<p align="center">
  <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/281214ce-ccec-42f5-8f5f-e3c7586ecbd9" alt="Image Description" width="50%">
</p>

* The REED switch element is dedicated to controlling the state of the device with the help of a magnet. The effect of the magnetic switch is visible on the STATUS LED.
* The D4 LED is an RGB status LED indicating the state of the device.
* The LED D8 is a charging status LED:
   * Blue for wireless charging
   * Green when device is fully charged
* The LED D10 is another charging LED and turns RED when the device is charging.
* SW1 is the only physical button dedicated to resetting the board.
* SWA is the DIP switch for selecting the antenna output.
   * SWA OFF / SWA ON => SMA output (J9)
   * SWA ON / SWB OFF => u.FL output (J8)
   * SWA ON / SWB ON => Pad (SP1)
* The Flash memory (IS25P128) is a 128 Mbits flash memory used configured with LittleFS.
* Coil + / Coil - is the output connector dedicated to the wireless charging coil.
* AMT02 is the patch ceramic antenna dedicatedly connected to the ZOE-M8Q Ublox GNSS.

The image below showcases the bottom face of the Linkit CORE v3 board.
<p align="center">
  <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/21a173fd-11ba-4a13-bac8-5137a7008b37" alt="Image Description" width="50%">
</p>

* J4 is the DEBUG trace connector:
    * DBG provides trace output at (460800-8-N-1-NoFlow),
    * GND pin serves for debugger connectivity,
    * VRECT pin: Acts as the synchronous rectifier output and input from the wireless chipset (STWLC68) for the main LDO linear regulator.
* J1 is the GNSS connector, useful for debugging or configuration with the uBlox application.
* J10 is the PV solar input, where you connect the positive (+) and negative (-) terminals of the solar panel.
* J7 is the battery connector (2.54mm header), with a warning about the absence of reverse polarity protection.
* J5 is an external connector useful for adding other sensors or peripherals.
   * Battery voltage output
   * 3 External GPIO, which could also be configured as I2C,
   * One UART output (RX/TX),
   * Two ground pins.
* The four small squares at the edge of the board are used for the saltwater pins (1 input and 1 GND on one side, and 1 output and 1 GND on the other side).
* U8 is the pressure sensor, but you can add a small PCB (available with Arribada) to enable an I2C output.

## Horizon

# Software

## Linkit CORE

### Start procedure
<p align="center">
   <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/1f4b5652-0072-4ea0-86b0-ac928612b5d4" alt="Image Description">
</p>

### State Machine 

The following image show the state machine of the firmware :
<p align="center">
  <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/55933869-3a78-46ba-b4c9-ff82f5422b27" alt="Image Description" width="50%">
</p>

* BOOT State: transient state required to prepare the system, initialise all devices, format the file system, etc
* CONFIGURATION State: state that is only ever activated by the reed switch
* OPERATIONAL State: state that is entered when not configuring and post-boot if the configuration is present and correct
* ERROR State: state that is entered on unrecoverable error

Note that it shall always be possible to activate CONFIGURATION state once the system has booted.

## Pylinkit

## GenTracker





