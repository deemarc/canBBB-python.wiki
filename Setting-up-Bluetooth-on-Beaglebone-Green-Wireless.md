# Setting up Bluetooth on Beaglebone Green Wireless

the main reference came from an example project of BBGW called [Bluetooth Device Detection with the BeagleBone Green Wireless](https://www.seeed.cc/Bluetooth-Device-Detection-with-the-BeagleBone-Green-Wireless-p-1601.html). But to be able to do so we needs to provide an internet to our Beaglebone so, it can download any necessary data.

## share internet using ethernet over usb in BBGW

1. Login via SSH
`ssh 192.168.7.2 -l root`
2. Tell BBGW that if it want to connect to internet it need to pass to the gateway at our host PC
` sudo /sbin/route add default gw 192.168.7.1`
3. On our host PC, we need to 'share' the internet connection to BBGW
3.1 navigate to:control panel-> Network Connection Panel
3.2 right click on the network with internet provided 'wifi, ethernet'
3.3 click properties
3.4 change onto sharing tab
3.5 tick on "Allow other network users to connect through this computer internet connection" 
3.6 the there should be a text box popping up for you to choose which network to share with choose the one with label:"Linux Ethernet/RNDIS Gadget" and click ok
3.6 from previous step it probably change your ip address on the network you connect to BBGW, so change it back to '192.168.7.1'
4. add a name server to translate the IP addresses into names and vice versa.
`echo "nameserver 8.8.8.8" >> /etc/resolv.conf`
5. try ping google to see if it can connect or not :)
`ping google.com`

## setting up Bluetooth
1. Make sure your BBGW sw is up to date
`sudo apt-get update && sudo apt-get upgrade` 
2. Install the Bluetooth library prerequisites
`sudo apt-get install build-essential python-dev libbluetooth-dev` 
3. Use the Python package manager to install our Bluetooth framework.
`sudo pip install pybluez` 
3.1 For me there are failure occur but there also telling me what to do (my pip is to old and I need to install the new one)
4. start up our Bluetooth chipset
`sudo bb-wl18xx-bluetooth` 
