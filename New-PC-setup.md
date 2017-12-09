On December 9, 2017, I (`@petebachant`) came up to UNH to try to get a new computer setup with the tow tank motion controller, Ethernet serial server, NI cDAQ chassis, and NI USB-6211 (for wavemaker output). This page is meant to be a record of what was done.

1. Turned on on-board 120 VAC, on-board servo, and tow controller cabinet disconnects.
2. Logged on to the new OE-WAVE PC using the local `OEAdmin` account.
3. Logged in to GitHub on Chrome with my user account to start writing this page.
4. Hid Cortana from the taskbar.
4. Attempted to install [Chocolatey](https://chocolatey.org/) from a command prompt (Windows key --> cmd --> enter).
    1. Did not have admin rights to make changes to computer, so I will probably only be able to make
       changes in this home directory. This could be an issue later.
5. Tried to delete shortcuts from desktop but needed admin rights to do this.
6. Downloaded the [Anaconda installer](https://www.anaconda.com/download/). Ultimately it would be great if we could use
   Anaconda instead of Python(x,y), since Python 2.7 is being deprecated in 2020, but there may be some packages that
   aren't available for Python 3 yet. More on this later.
7. Opened up NI-MAX to see if I could connect to all the devices.
8. Logged into the cDAQ-9188 using the credentials listed in https://github.com/UNH-OE/wave-tow-tank-admin.
9. Clicked "Add device" in NI-MAX to add the cDAQ-9188 to the system. After this, the modules were discovered.
   Note that the Global Virtual Channels should also be backed up in 
   [this repository](https://github.com/UNH-OE/wave-tow-tank/blob/master/NI-MAX/configData.txt), but those should
   only be necessary to run TurbineDAQ.
10. Checked the USB-6211 test panels in NI-MAX to ensure we could communicate with that--looks good.
11. Checked the 9205 test panels similar to above--looks good.


## TODO

Things I wasn't able to do today: