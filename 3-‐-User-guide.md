# Prerequisites 

| Item                        | Notes                                                                                                                                   |
|-----------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Segger J-Link              | Required for initial programming boards with combined u-boot + softdevice + application image.                                           |
| Laptop PC                   | Windows 10, Linux or MacOS with a Bluetooth adapter                                                                                    |
| Python3 distribution       | Must be installed for using pylinkit package.                                                                                           |
|                            | Using a VM May cause reliability and speed issues with the pylinkit package.                                                                       |
| Nordic Command Line Tools  | Installed on Linux PC. See [Nordic Semiconductor website](https://www.nordicsemi.com/Software-and-tools/DevelopmentTools/nRF-Command-Line-Tools) for more information. |
| 4.2V Battery               | For operational usage after programming.                                                                                                |
| Software distribution      | The following files are required for first-time programming:                                                                                                    |                             | - LinkIt_XXXX_board_merged-vX.Y.Z.zip                                                                                                |
|                             | - pylinkit-vX.Y.Z.zip                                                                                                                 |
|                             | If running a firmware upgrade over BLE, you will require the following file:                                                           |
|                             | - LinkIt_XXXX_board-vX.Y.Z.img                                                                                                        |
|                             | If you are running a firmware upgrade over USB (DFU mode), you will require the following:                                             |
|                             | - LinkIt_XXXX_board_dfu-vX.Y.Z.zip                                                                                                    |
|                             | Note that XXXX is the model and can be one of: horizon, CORE, SB, UW. The same CORE/SB/UW software may be used for V1, V2, and V3 LinkIt hardware platforms. The horizon build must be used for Horizon V4 hardware. |
| USB serial cable            | A 3.3V FTDI USB serial cable is recommended to obtain debug trace output.                                                               |
| Horizon board               | V4.1                                                                                                                                              |
| LinkIt board                | V1, V2 or V3                                                                                                                                              |
| Magnet                      | Required to control the reed switch labelled SW3 on the PCB.                                                                            |


# Programming

## Initial

The following steps need only be carried out once for each board.

1. Apply power by either attaching USB cable from J2 to your PC or powering with a 4.2V battery directly using J1.
2. Insert J-Link tag-connect header into the J3 using the three locating holes in the PCB and firmly push down
3. Run the following commands to flash the combined bootloader & soft device image

`nrfjprog -f nrf52 --eraseall ` 

`nrfjprog -f nrf52 --program LinkIt_XXXXXXX_merged-vX.Y.Z.hex --sectoranduicrerase  `

`nrfjprog -f nrf52 --reset  `


The bootloader and application firmware is now successfully programmed.

## Update

1. Power the device then press and hold both SW1 (RESET) and SW2 (BOOT) simultaneously
2. Release SW1 (RESET)
3. Confirm the STATUS LED turns green and the following USB device is visible

 `Bus 003 Device 023: ID 1915:521f Nordic Semiconductor ASA`

4. Run the following command to program the application image over DFU

`nrfutil dfu usb-serial -p /dev/ttyACM0 -pkg LinkIt_XXXX_dfu-vX.Y.Z.zip` [linux]

`nrfutil dfu usb-serial -p COMx -pkg LinkIt_XXXX_dfu-vX.Y.Z.zip` [windows]

A progress bar will indicate when the application image has transferred. The device will now automatically boot into the new application image.

## Update from Horizon to Linkit firmware (or Linkit to Horizon)

If you have previously programmed a Horizon or Linkit device, the QSPI memory may not be fully erased using the `-nrf52 --eraseall` command alone.

Instead, running the qspi.ini script (refer to the command below) will perform a complete erase of this memory space and should resolve any residual issues caused by running different firmware versions in the past.

The extension has been changed from .ini to .txt to be uploaded.
[qspi.txt](https://github.com/arribada/CLS-Argos-Linkit-CORE/files/14896697/qspi.txt)


Here is an example of programming Horizon firmware onto a board that was previously running Linkit firmware (and vice versa).


`nrfjprog -f nrf52 --eraseall nrfjprog --qspiini qspi.ini --qspieraseall` (optional if unit has been used with other firmware releases such as LinkIt CORE)

`nrfjprog -f nrf52 --program s140_nrf52_6.1.1_softdevice.hex --sectorerase`

`nrfjprog -f nrf52 --program horizon_bootloader_v1.3rc_d4a24118.hex --sectoranduicrerase`

`nrfjprog -f nrf52 --reset`


## OTA update

You will first require a firmware update image file LinkIt_horizon_board-vX.Y.Z.img. To execute a firmware update over BLE, run the
command `pylinkit --device xx:xx:xx:xx:xx:xx --fw LinkIt_horizon_board-vX.Y.Z.img`

The firmware image files since v0.17 are approx. 400KB and the process can take 4-5 minutes over the BLE link

Note that once the firmware file has been received, it is necessary to perform a device reset for the firmware update to take effect. Refer to Reset
the hardware section.

# Starting

<p align="center">
   <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/1f4b5652-0072-4ea0-86b0-ac928612b5d4" alt="Starting process" width="50%">
</p>

# Reed switch and LED status output

The following table outlines the system states and expected STATUS LED output.

| System State         | User Action To Initiate               | STATUS LED                                                                                                                                                                                                                                                                                                                                                                                     |
|----------------------|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Powered Off          | Off                                   | Off                                                                                                                                                                                                                                                                                                                                                                                             |
| Boot State           | Hold magnet over reed switch         | * WHITE - while running u-boot and during firmware update <br> * FLASHING WHITE - application boot state entered <br> * Transitions to Pre-Operational State after 2 seconds                                                                                                                                                                                                                         |
| Pre-Operational State | None, this state is entered immediately after Boot State <br> A magnet may be used with the reed switch to select options: <br> 1. Go operational - wait for SOLID GREEN LED and then remove the magnet <br> 2. Go to configuration - wait for SOLID BLUE LED then remove the magnet <br> 3. Power off - wait for RAPID FLASHING WHITE <br> | * FLASHING GREEN 5 seconds - entering operational with battery nominal <br> * FLASHING YELLOW 5 seconds - entering operational with battery low <br> * WHITE - magnet is engaged with reed switch <br> The system will transition to Operational State
| Operational State    | None, this state is entered 5 seconds after Pre-Operational State <br> A magnet may be used with the reed switch to select options: <br> 1. Go operational - wait for SOLID GREEN LED and then remove the magnet <br> 2. Go to configuration - wait for SOLID BLUE LED then remove the magnet <br> 3. Power off - wait for RAPID FLASHING WHITE <br> | If the LED_MODE parameter is set accordingly then additional LED indications are: <br> * FLASHING CYAN GNSS powered <br> * SOLID GREEN GNSS fix acquired <br> SOLID RED GNSS fix failed <br> * SOLID MAGENTA - Argos TX active, includes TCXO warm-up time 
| Error State          | None, this state is entered 15 seconds after Idle State or immediately if an error occurs during Boot State | FLASHING RED 5 seconds                                                                                                                                                                                                                                                                                                          |
| Configuration State  | Hold magnet over reed switch for 3 seconds or select from Menu State <br> A magnet may be used with the reed switch to select options: <br> 1. Go operational - wait for SOLID GREEN LED and then remove the magnet <br> 2. Go to configuration - wait for SOLID BLUE LED then remove the magnet <br> 3. Power off - wait for RAPID FLASHING WHITE <br>| FLASHING BLUE - no BLE connection present <br>|
|| A magnet may be used with the reed switch to select options: <br> 1. Go operational - wait for SOLID GREEN LED and then remove the magnet <br> 2. Go to configuration - wait for SOLID BLUE LED then remove the magnet <br> 3. youPower off - wait for RAPID FLASHING WHITE <br>| SOLID BLUE - BLE connection present |

:information_source: Note that in the event of an Error State, the user can intervene by immediately holding a magnet for 3 seconds over the reed switch to enter Configuration State. It is then recommended to execute the factory reset command from pylinkitto attempt to clear the cause of the error.

:information_source: A typical cause of the Error State is following a firmware update where the parameters or log file format has changed and the existing file is no longer compatible. It is necessary to perform a factory reset after the firmware update has been completed when this happens.

# Charging

The Horizon Linkit Core can charge the battery via three hardware options and can also operate without charging the battery:
* The USB battery charger (BQ24230)
* The wireless charger (STWLC68)
* The solar charger (SPV1050) => :warning: A strap is required to connect VSTORE to VBAT on Linkit.
* Direct connection on VBAT without charging the battery (Primary)

To select one of these options, it is necessary to solder/desolder resistors on the Linkit PCB.

|      | R1     | R2     | R3     | R4     |
|------|--------|--------|--------|--------|
| Solar| No     | Yes    | No     | Yes    |
| Wireless | Yes | No     | Yes    | No     |
| USB  | Yes    | No      | Yes   | No      |
| Primary| No   | No     | No     | Yes    |

Note: The Horizon board can only be charged via USB.

The underwater device is equipped with the wireless charger, below the charging procedure
<p align="center">
   <img src="https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/f87aadce-2a23-4ebd-b39c-2165ebed632d" alt="Charging process" width="50%">
</p>

:information_source: Note: If the device is in dive mode, plugging the board into the wireless charger will disengage the dive mode automatically.

:information_source: Note: The charger chip (BQ24230) utilizes dynamic power-path management (DPPM), enabling the system to power up while simultaneously and independently charging the battery. However, if the USB power source is inadequate or if the device is drawing significant power, the charging process may not receive sufficient power, resulting in slow or insufficient charging.


# Configuring

## Configure with Pylinkit

## Parameters

# Calibrating

# Data 

## Retrieval

## Erase

## Live position

# Application

## LED status

## Underwater detection

## Dive mode

## GNSS Scheduling

## Reed switch

# Others

## Debugging

## Erasing

## Resetting

## AssistNow offline

## GUI

## Fault conditions







