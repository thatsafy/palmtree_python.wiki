## USB-Connection and Troubleshooting
Device has an USB-connection which powers the PyBoard but also can be used for file transfer for code files or  
to troubleshoot the device with command line output.  
**Linux**  
For troubleshooting/terminal output:  
Plug in the USB-cable and open a terminal emulator of your choice.  
To open connection, type: sudo screen /dev/ttyACM0  

In case of screen not installed:  
*  Debian-based (Ubuntu etc.): sudo apt-get install screen
*  Red Hat-based (such as Fedora): sudo dnf install screen or sudo yum install screen
*  For other distribution please refer to the user forums and such.

With connection now opened you can do a soft reboot with CTRL+D.  
If above does not work, try pressing CTRL+C twice to stop currently operational program.  

To transfer files memory stick on the PyBoard needs to be mounted first.  
Memory stick device/partition name is in format /dev/sdX1.  
the 'X' can be determined using either lsblk or blkid. If unsure which partition is correct,  
try unplugging the USB-cable and running previous command(s) and then compare the lists.  
To mount the memory stick, type: sudo mount /dev/sdX1 /mnt/usb (latter is the mount point which can be changed if wanted).  
If mount point does not exist, create one: sudo mkdir /path/to/mountpoint e.g. sudo mkdir /mnt/usb  
Now you can start transferring files with tool you prefer. Example command for 'cp':  
sudo cp file.py /mnt/usb

**Windows**  
First to get terminal view:  
Software recommended to be installed/downloaded before starting:
* [PuTTY](http://www.putty.org/)
  * we recommend the standalone executable, no need for installation

First start PuTTY and you should see the basic view.  
<!--![PuTTY Default View](http://i.imgur.com/co7yBa3.png =120x)-->
<img src="http://i.imgur.com/co7yBa3.png" width="300px">  
To get the name of the address open device manager and look for 'Ports (COM & LPT).  
There get down the name of USB Serial device (example 'USB Serial Device (COM3)).  
Next in PuTTY in address field, type devices e.g. COM3 and speed 115200. Connection type 'serial'.  
(Optional) Save connection in saved sessions first by giving a name and clicking 'Save'.  
Connect to device using bottom 'Open' button.  
<img src="http://i.imgur.com/cvIKQQy.png" width="300px">  
  
Currently running program can be restarted with CTRL+C and CTRL+D. CTRL+C is for cancel and CTRL+D is soft reboot.  
  
File transfer:  
Files can be transferred via windows explorer and navigating to the memory stick which is connected with USB-cable previously plugged in.  
  