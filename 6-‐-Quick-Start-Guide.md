This guide is intended for users who have purchased a Linkit or Horizon board directly from CLS or Arribada and are unboxing the device for the first time. It assumes that Linkit firmware has been pre-programmed onto the device and you are seeking guidance to quickly setup and test the device on a computer running either Windows 10 or 11. Your computer will also need Bluetooth, which is commonly found on laptops but may be missing from a desktop computer. If so, a USB Bluetooth dongle is recommended as communication to a Linkit or Horizon board is solely by Bluetooth and not USB.

## Step 1) Preparing to install the Pylinkit software tool

The [Pylinkit software tool](https://github.com/arribada/CLS-Argos-Linkit-pylinkit) requires Python 3.9. [Download a suitable installed for Python 3.9](https://www.python.org/downloads/release/python-390/) and during the installation process, make sure to check the box that says "Add Python 3.9 to PATH". This makes it easier to run Python from the command line. Once installed we will install the Pylinkit software tool using the command prompt. Also download a ZIP file of the Pylinkit software tool itself and extract the folder to a new folder of your choice.

Here is an example screenshot of the [Windows x86 executable installer](https://www.python.org/ftp/python/3.9.0/python-3.9.0.exe) when installing Python. Notice the tick box "Add Python 3.9 to PATH".

![image](https://github.com/user-attachments/assets/5c7934b3-627e-465e-a9cd-51182c7994cc)

## Step 2) Installing the Pylinkit software tool

Restart your computer if you have just installed Python 3.9 running Windows so that the PATH can be established, otherwise if you already had Python, open a command prompt as Administrator and navigate to the folder where you extracted the Pylinkit software tool. Look for the file setup.py to confirm you are in the correct sub-directory. To install the tool, run `python setup.py install`. Your command prompt will look something like the following:

![image](https://github.com/user-attachments/assets/07c56e27-ea40-4721-95c1-5b9818480116)

The installation script should run and output the following successful installation message. Note - if you receive a message that Python is already running with the error message "the process cannot access the file because it is being used by another process" then it is likely that you have already installed Pylinkit previously. If so you should manually remove the .egg file from the directory indicated and re-run the command again.

If successful you will see "Finished processing dependencies for pylinkit==3.X.X"

![image](https://github.com/user-attachments/assets/d710d3ba-8245-4d5f-bf2a-397c8accb997)

## Step 3) Communicating with your Linkit or Horizon board using Pylinkit

Now that you have installed the Pylinkit software tool we can scan for active Bluetooth devices. To place your device into Bluetooth mode, first connect a battery. A white LED will flash momentarily. Hold a magnet next to the reed switch until you see a white LED and hold the magnet in place until it starts flashing. At this point remove the magent. Your device is now booting up and will continue until you see a flashing cyan LED indicating that it is searching for a GPS fix.

To place the device into Bluetooth mode, hold the magnet on the reed switch again until you see a dark blue LED. When you see the dark blue LED remove the magnet. The dark blue LED will start to flash. The device is now in Bluetooth pairing mode and can be detected using the Pylinkit software tool.

To scan for the device run the following command from command prompt `pylinkit --scan`. You should see the device in the scan:

![image](https://github.com/user-attachments/assets/f25dbfc8-ef47-4bae-be9e-0f945b419e07)

If you don't see the device, try moving it nearer and confirming that your Bluetooth dongle is working by running `pylinkit --scan --debug`. The --debug argument will also show you other Bluetooth devices, such as your phone, and is useful if you want to confirm that your computer is scanning normally.

To connect to the device, use the UUID of the device from the scan as below. As the UUID in the screenshot above is D0:B3:95:32:48:63 you would enter the following to connect to the device and then request to download a config file, log etc:
`pylinkit --device D0:B3:95:32:48:63`

![image](https://github.com/user-attachments/assets/b51a42c5-1223-45d2-a360-962eeb46b8a0)

To download the default configuration file use the following command, replacing the UUID with your own device's UUID. The `--parmr` argument means "Parameter Read".

`pylinkit --device D0:B3:95:32:48:63 --parmr get_config.txt`

For a full list of possible commands run: `pylinkit --help`

To edit the config file you just downloaded simply open it in a text editor (Notepad++ etc) and change the variables according to the guide. 

![image](https://github.com/user-attachments/assets/887937e1-c251-4f7b-9491-ad02bd889b17)

Once ready to push the config file back to the device, save it, and run the following command to re-connect and push the configuration file across:

`pylinkit --device D0:B3:95:32:48:63 --parmw get_config.txt`

The dark blue LED will become solid and the config file will be written. Once written the dark blue LED will continue to flash again. Note - if at any time it takes several minutes between commands the device may timeout and go to sleep. If it does, simply wake it again by holding the magnet until the white LED starts to flash and then remove the magnet, replace it again and hold it until you see the dark blue LED show. Once you see the dark blue LED remove the magnet to re-activate the Bluetooth advertising mode.











