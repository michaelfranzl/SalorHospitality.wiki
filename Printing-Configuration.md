# Printing configuration

Most thermal receipt printers (USB, Epson and Metapace amongst many others) create a device node (a special file) in the directory `/dev`. Once this device node is available, Salor Hospitality can access it and directly write data to it, which causes the printer to print.

Depending on the printer, these USB device nodes are named like this:

`/dev/usb/lp0`  
`/dev/usb/lp1`  
etc.

or:

`/dev/usblp0`  
`/dev/usblp1`  
etc.

If a serial (RS232) printer is used and you are connecting to it via an USB-to-RS232 converter, you get device nodes like this:

`/dev/ttyUSB0`  
`/dev/ttyUSB1`  
etc.

To configure a thermal ESC/POS printer:

1. Go to the Vendor screen of the main menu
2. Click on "Add Printer"
3. Specify a Name, which can be any string, e.g. "Kitchen Printer"
4. Specify a Path -- e.g. /dev/usb/lp0
5. Click on the button called "Edit" on the top of the screen to save the configuration
6. Make sure you have assigned the printers defined on the Vendor screen to your previously created Categories.




Once you connect a printer, you can also click on the button "Identify printers" on the Vendor screen of Salor Hospitality. This tries to print a test ticket on the most common device nodes found in `/dev`. If your printer actually responds to that, you can find the specific path on the test ticket that has been printed out. This path has to be entered into the "Path" text field of the defined printer on the Vendors screen.

If the button "Identify printers" does not work for you, you alternatively can inspect the `/dev` directory with `ls -al /dev/usb/lp*` or `ls -al /dev/ttyUSB*` to find out which device nodes have been created.

If you still cannot find the device node, you can run `udevadmin info` and watch the output on the screen while you plug the USB cable of your printer in. The output should contain the used path.

Don't forget to save the Vendor's settings screen, assign printers to categories, and as soon as you take an order, your printer should print.