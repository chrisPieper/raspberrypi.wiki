## Why?
I am tired of paying for garage door openers when they break (frequently). I wanted to be able to open and close either garage door using my cell phone.

## Hardware
The hardware list is short and simple.
* A Raspberry Pi 3 B
* A dual relay board with optical couplers
* 5 jumper wires
* Speaker wire to each garage door opener

## Software
Python is used to control the relays through the GPIO pins. The relay control occurs in one module. The press() function momentarily switches a relay and then turns it back off. Configuration is via the YAML file, static/config.yaml.

The IP address must be part of the LAN. Once the LAN member ship is verified the MAC address is retrieved from the ARP (Address Resolution Protocol) process. The MAC address is checked against the list of approved MAC addresses.

The main module, app.py, brings everything together. All activity (button presses) will be logged. The log files will rotate every day with the maximum of 7 log files. All configuration is maintained the the static/config.yaml file.

The user interface is provided by the Flask micro web framework and flask_bootstrap. The user interface is a title, two buttons and message area that appears below the buttons when they are pressed. Two error pages are available for errors 403 (forbidden) and 500 (internal server error).

© 2020 GitHub, Inc.