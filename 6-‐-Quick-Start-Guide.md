This guide is intended for users who have purchased a Linkit or Horizon board directly from CLS or Arribada and are unboxing the device for the first time. It assumes that Linkit firmware has been pre-programmed onto the device and you are seeking guidance to quickly setup and test the device on a computer running either Windows 10 or 11.

## Step 1) Preparing to install the Pylinkit software tool

The [Pylinkit software tool](https://github.com/arribada/CLS-Argos-Linkit-pylinkit) requires Python 3.9. [Download a suitable installed for Python 3.9](https://www.python.org/downloads/release/python-390/) and during the installation process, make sure to check the box that says "Add Python 3.9 to PATH". This makes it easier to run Python from the command line. Once installed we will install the Pylinkit software tool using the command prompt. Also download a ZIP file of the Pylinkit software tool itself and extract the folder to a new folder of your choice.

Here is an example screenshot of the [Windows x86 executable installer](https://www.python.org/ftp/python/3.9.0/python-3.9.0.exe) when installing Python. Notice the tick box "Add Python 3.9 to PATH".

![image](https://github.com/user-attachments/assets/5c7934b3-627e-465e-a9cd-51182c7994cc)

## Step 2) Installing the Pylinkit software tool

Restart your computer if you have just installed Python 3.9 running Windows so that the PATH can be established, otherwise if you already had Python, open a command prompt as Administrator and navigate to the folder where you extracted the Pylinkit software tool. Look for the file setup.py to confirm you are in the correct sub-directory. To install the tool, run `python setup.py install`.

The installation script should run and output the following successful installation message:



