## Change bootloader

The following steps need only be carried out once for each board.

1. Apply power by either attaching USB cable from J2 to your PC or powering with a 4.2V battery directly using J1.
2. Insert J-Link tag-connect header into the J3 using the three locating holes in the PCB and firmly push down
3. Run the following commands to flash the combined bootloader & soft device image

`nrfjprog -f nrf52 --eraseall ` :warning: this will erase the calibration of the board !! 

`nrfjprog -f nrf52 --program LinkIt_XXXXXXX_merged-vX.Y.Z.hex --sectoranduicrerase  `

`nrfjprog -f nrf52 --reset  `


The bootloader and application firmware is now successfully programmed.

# Compiling

# Testing

# Deploying

# Adding sensors

# Adding boards