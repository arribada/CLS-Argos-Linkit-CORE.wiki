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



![image](https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/21a173fd-11ba-4a13-bac8-5137a7008b37)
![image](https://github.com/arribada/CLS-Argos-Linkit-CORE/assets/130528823/281214ce-ccec-42f5-8f5f-e3c7586ecbd9)

For trace debugging refer to above diagram for position of TX and GND pins on header J4.
Please note that you can select the antenna output with SW2 antenna selection switch. Refer to the PCB silkscreen for the required positions of SWA and SWB to select either SMA, u.fl or Pad.

## Horizon

# Software

## Linkit CORE

## Pylinkit

## GenTracker





